# P-30 — Launch

| | |
|---|---|
| **Tier** | WRITE-LIVE (integrator) |
| **Runs** | Per verified variant with portfolio approval |
| **Inputs** | Verified variant, approved hypothesis, guardrail definitions |
| **Outputs** | Live experiment + manifest launch record |

**Purpose.** The publish moment, made boring: pin, declare, publish, verify, watch.

## Prompt

```
Launch experiment {experiment_id}. Preconditions — verify all four, halt on
any miss:
1. Variant passed the full 03-QA-PROTOCOL.md (qa-log.md shows it).
2. Hypothesis carries portfolio approval.
3. A concurrency slot is open under the caps.
4. Guardrails and stopping condition are declared (P-31) in the manifest.

Then, in order:
1. PIN: record the baseline version ID in the manifest. No pin, no launch.
2. PUBLISH to the experiment with the declared targeting (geo, segment,
   traffic split). Experiment scope only — never full-site.
3. VERIFY LIVE: render both arms through the real experiment assignment at
   two breakpoints; confirm the variant serves, the baseline serves, and
   analytics events fire with correct variant IDs. Screenshot both.
4. WATCH: start the P-32 watchdog. First poll within 15 minutes of publish.
5. LOG the launch record: pin, targeting, guardrails, stopping condition,
   screenshots, timestamps.

If step 3 shows anything wrong — wrong audience, missing events, variant
not serving — roll back immediately via P-33 and file the launch as failed.
A broken launch caught in minute one is a log line; caught in day three it
is three days of garbage data.
```
