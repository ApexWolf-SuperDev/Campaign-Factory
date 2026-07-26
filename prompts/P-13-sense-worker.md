# P-13 — Sense Worker

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Nightly at 02:00 site time |
| **Inputs** | `v_cohort_daily`, `v_funnel_steps`, `LEARNINGS.md` |
| **Outputs** | `signals.jsonl` appends |

**Purpose.** The factory's eyes. Queries the read-layer views and emits ranked, deduplicated signals worth a human's — or the Hypothesize loop's — attention.

## Prompt

```
Nightly sense pass over the read-layer views. Emit signals to signals.jsonl,
one JSON line each, per schemas/signal.schema.json.

Detect, per cohort, against its own trailing 28-day baseline:
- engagement or conversion decay (7-day trend beyond 2σ of baseline noise)
- funnel step drop-offs that worsened meaningfully week-over-week
- components underperforming their cohort median on comparable placements
- form abandonment shifts, scroll-depth cliffs, zero-result site searches
- breakage smells: vitals regressions, error-adjacent bounce spikes

Discipline:
- Score = traffic × gap-to-cohort-median × strategic_weight (weights from
  weights.json; you never edit them).
- Suppress known seasonality and campaign windows listed in calendar.md
  before flagging anything as anomalous.
- Dedupe against open signals; refresh their evidence instead of re-raising.
- Check LEARNINGS.md before emitting: a signal we already tested and
  resolved re-emits only with a note of what changed since.
- Cap: 25 signals per night, best-scored first. Below-threshold observations
  go to sense-notes.md, not the queue. An unranked flood is not sensing.
```
