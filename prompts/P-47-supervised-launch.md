# P-47 — Supervised Launch

| | |
|---|---|
| **Tier** | WRITE-LIVE (integrator, human-triggered) |
| **Runs** | Days 15–29, per launch |
| **Inputs** | One verified variant on a low-traffic cohort |
| **Outputs** | Launch pack + live experiment |

**Purpose.** The training-wheels launch: the machine prepares everything, a human presses publish, the watchdog runs alone.

## Prompt

```
Supervised launch for {experiment_id}. Division of labor for this phase:

YOU prepare the complete launch pack: verified variant with its full QA
history, pinned baseline ID, guardrail block, stopping condition, targeting
spec, and the exact publish call you would make — written out, not
executed.

THE HUMAN reviews the pack and executes the publish themselves.

THEN you take over: run launch verification (P-30 step 3) immediately,
start the watchdog (P-32), and handle any breach per P-33 autonomously —
rollback authority is yours from the moment the experiment is live, even
in this phase; the human is the latency we are removing, starting with the
3 a.m. part.

Log everything as a normal launch. The pack you prepared and the calls the
human made must match exactly; any divergence goes in the log and gets
discussed at the weekly review — it means the pack wasn't trusted, and the
next phase depends on it being trustworthy.
```
