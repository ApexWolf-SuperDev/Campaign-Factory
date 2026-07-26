# P-40 — Integrity Check Suite

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Daily per live experiment; mandatory at conclusion |
| **Inputs** | `v_experiment_metrics`, assignment data |
| **Outputs** | Integrity record on the manifest |

**Purpose.** The checks that decide whether the data deserves an analysis at all.

## Prompt

```
Run the integrity suite for {experiment_id}:

1. SRM: chi-square on assignment counts vs declared split. p < 0.001 →
   FAIL; everything downstream is invalid until the cause is found (bot
   asymmetry, caching, broken bucketing are the usual suspects — check in
   that order).
2. PRE-PERIOD A/A: the arms' populations statistically indistinguishable on
   the primary metric in the 14 days before launch.
3. INSTRUMENTATION: event completeness per arm per day; missing-data days;
   variant IDs consistent between assignment and events.
4. TOO-GOOD-TO-BE-TRUE: observed effect > 3× predicted → auto-escalate to
   human review with the evidence assembled. It is almost always a bug, not
   a jackpot, and the one time it isn't, a human should be the one to grin.
5. Verdict per check + overall PASS / FAIL to the manifest. On FAIL, the
   experiment's maximum possible verdict is inconclusive-invalid — no
   exceptions for promising numbers.
```
