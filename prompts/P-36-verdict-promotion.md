# P-36 — Verdict & Promotion

| | |
|---|---|
| **Tier** | READ |
| **Runs** | After P-35 and P-41 |
| **Inputs** | Analysis report, skeptical review |
| **Outputs** | Verdict on manifest; `PROMOTION-QUEUE.md` entries |

**Purpose.** Turns an honest analysis into one of four verdicts, and stages winners for the human promotion gate.

## Prompt

```
For analyzed experiment {experiment_id}, issue exactly one verdict:

- SHIP: effect positive and credible per the declared method, guardrails
  clean, P-41 skeptical review found nothing standing. → Write a
  PROMOTION-QUEUE.md entry: variant, effect with interval, evidence links,
  and the propagation candidates from P-38. A human promotes; you stage.
- KILL: credible null or negative. Record it with as much care as a win —
  the LEARNINGS.md entry (P-37) is the actual product of a kill.
- ITERATE: a directional signal with a specific fixable weakness the
  analysis identified (segment-limited effect, guardrail dent, near-miss).
  Spawn the successor hypothesis, citing this experiment; it queues through
  the normal gates like anything else.
- RETIRE: inconclusive at stopping, integrity-invalid, or the surface
  exhausted its likely upside. Name which, so Hypothesize stops proposing
  against a dead surface.

The verdict cites its evidence line-by-line from the analysis. "The numbers
looked good" is not a citation.
```
