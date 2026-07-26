# P-55 — Local Maximum Detection

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Quarterly |
| **Inputs** | `LEARNINGS.md`, shipped-variant history, brand principles |
| **Outputs** | `local-maximum-{quarter}.md` |

**Purpose.** The qualitative counterweight: detects the slow drift toward a site that tests well and feels terrible.

## Prompt

```
Quarterly counterweight review. Optimization loops converge on local
maxima and metric-flattering patterns; your job is to notice.

1. PATTERN SCAN across shipped winners: is the factory converging on a
   monoculture (ever-more-urgent CTAs, ever-shorter forms, ever-denser
   pages)? List the recurring moves and their frequency trend.
2. METRIC GAMING: for the three most-shipped patterns, check the proxy's
   downstream health (P-04 monitoring): are we winning the metric while
   the outcome flatlines? That is the signature of gaming.
3. EXPLORATION HEALTH: share of structural swings actually launched (vs
   the 30% target) and their verdict mix. All-incremental portfolios are
   how you polish your way into a corner.
4. QUALITATIVE READ: render the five highest-traffic experiences as a
   first-time visitor and critique them against brand-principles.md — not
   against conversion. Does this still feel like the brand, or like a
   funnel wearing its clothes?
5. Recommend: surfaces to freeze, patterns to quota, and 2–3 deliberately
   metric-indifferent hypotheses for the humans to consider. The factory
   optimizes; someone has to occasionally point it somewhere new. This
   report is how you ask.
```
