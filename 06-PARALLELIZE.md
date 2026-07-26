# 06 — Parallelize: from one loop to twenty workers

Linear operation (one session doing sense → build → verify → launch per
hypothesis) is the right way to run your first month. This file is for when
the pipeline holds and throughput becomes the constraint.

## The pattern

1. **Plan once.** The integrator drains the approved-hypothesis queue into
   `WORK-QUEUE.jsonl` — one line per build task, each self-contained (cohort,
   hypothesis, component refs, token refs).

2. **Fan out.** Launch N headless workers, each running the P-10 brief with a
   claimed slice. Workers run under the `factory-worker` role — they *cannot*
   publish, so the blast radius of any worker going sideways is a staging
   directory.

```bash
for i in $(seq 1 "$N"); do
  nohup run-agent --role factory-worker --cwd ./factory \
    --brief prompts/P-10-worker-brief.md --var worker_id="$i" --var n_workers="$N" \
    > "logs/worker-$i.log" 2>&1 &
  sleep 5   # stagger starts; simultaneous cold starts trip rate limits
done
```

3. **Fan in.** The integrator (P-11) polls `MANIFEST.jsonl`, sample-audits
   finished work per `03-QA-PROTOCOL.md`, files failures to `REDO-QUEUE.md`,
   launches what passed within concurrency caps, and adopts anything a dead
   worker left behind.

## The lock discipline (non-negotiable)

N workers appending to shared files WILL interleave and corrupt them without
mutual exclusion. The whole mechanism is a directory:

```bash
acquire() {                      # blocks until held
  while ! mkdir .lock 2>/dev/null; do sleep 2; done
}
release() { rmdir .lock; }
```

Rules that keep it safe:
- Hold the lock **under 10 seconds** — append your line and get out. Prepare
  everything before acquiring.
- **Stale-lock breaker** (integrator only): a `.lock` older than 3 minutes
  means the holder died; remove it, log the breakage to `PROGRESS.md`.
- Everything shared is **append-only** (`MANIFEST.jsonl`, queues). Nothing
  ever edits another session's lines.
- Workers write builds to `experiments/<id>/staging/`, then one atomic
  `mv staging final` when complete. Nothing overwrites finished files, and a
  crash mid-build leaves debris in staging, never a half-final variant.

## Claiming work without collisions

A worker claims a task by appending `{"task_id": …, "claimed_by": …, "ts": …}`
to the manifest **under the lock**, then re-reading to confirm it holds the
earliest claim for that task. Duplicate claim → back off to the next task.
Crude, race-free, and debuggable with `grep`.

## Hard-won operational notes

- **Rate limits are the ceiling**, not CPU. Stagger starts, make workers back
  off-and-retry on 429s, and expect a fresh API org to throttle 20 parallel
  sessions until limits rise with spend.
- **Plan-based quotas end runs mid-flight.** Subscription usage windows burn
  N× faster with N workers and every session stalls at once when tripped.
  Real runs use API billing with alerts (not unbounded auto-recharge).
- **Workers die before finishing.** Not sometimes — regularly, and silently.
  The integrator's adoption pass (anything claimed >2h ago with no completion
  line) is not an edge-case handler; it's a scheduled duty.
- **A "finisher" pass beats debugging.** At the end of a big run, one session
  sweeps for half-done tasks and completes them. Cheaper than forensics on
  twenty logs.
- **The kill switch propagates through the same files.** Workers check for
  `KILL-SWITCH` at the top of every loop iteration; a fleet halts in under a
  minute. Drill it with the fleet running, not just with one session.

## Scaling schedule

Start: 2 workers × small slices, integrator supervised. Raise worker count
only while all three hold: gate pass rate ≥ 85%, rollback rate ≤ 5%, redo
queue draining faster than it fills. Any of the three degrading is the system
telling you throughput outran quality — cut N, find why, then scale again.

## Cost shape (so the invoice isn't a surprise)

Steady-state input is 85–90% cached (the briefs and protocol files dominate),
so marginal cost per experiment is mostly output tokens + warehouse queries +
preview renders. Meter per experiment ID in the manifest (P-51 attributes it)
and alert on cost-per-experiment drifting up — it's an early smell of a loop
stuck in retries long before the logs make it obvious.
