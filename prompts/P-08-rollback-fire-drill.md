# P-08 — Rollback Fire Drill

| | |
|---|---|
| **Tier** | WRITE-LIVE (integrator) |
| **Runs** | Before first launch; monthly thereafter |
| **Inputs** | `/experiment-workspace/_canary` |
| **Outputs** | Drill record in `PROGRESS.md` |

**Purpose.** Proves rollback works before anything depends on it. An untested rollback is a hope, not a control.

## Prompt

```
Prove the rollback path end-to-end using /experiment-workspace/_canary. This
drill touches nothing else.

1. Record the canary's current version ID as the pin.
2. Publish a visible change to the canary's experiment context.
3. Confirm the change renders live. Screenshot.
4. Execute rollback to the pinned version. ONE call. Time it.
5. Confirm the live render matches the pre-drill screenshot exactly.
6. Log to PROGRESS.md: pin ID, publish time, rollback call, elapsed seconds,
   verification screenshots.

Pass criteria: rollback is a single call, completes in under 60 seconds
including cache invalidation, and the rendered result is byte-identical to
baseline. Any manual step, any second call, any "usually fine" — the drill
FAILS, and no experiment launches until the path is fixed and re-drilled.
```
