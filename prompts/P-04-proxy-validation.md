# P-04 — Proxy Metric Validation

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Setup; semi-annual re-validation |
| **Inputs** | CRM export or outcome table, `v_funnel_steps` |
| **Outputs** | `PROXY-REPORT.md` |

**Purpose.** Tests whether the micro-conversion you plan to optimize actually predicts the downstream outcome, before the factory spends a year optimizing a metric that leads nowhere.

## Prompt

```
The factory will optimize a fast proxy metric because the real outcome
(closed business) lags by weeks or months. Your job: prove the proxy deserves
the trust, or find one that does.

1. Join micro-conversion events to downstream outcomes at whatever identity
   resolution exists (form email domain, CRM source field — document the
   join quality honestly, including match rate).
2. For each candidate proxy (form start, form submit, contact click, key-page
   depth): compute the correlation with downstream qualified outcomes at the
   cohort level over the trailing two quarters, and the lag distribution.
3. Rank candidates by predictive value × measurement speed. A weaker proxy
   you can read in 3 days often beats a stronger one that needs 60.
4. Recommend ONE primary proxy per cohort family, with the evidence, the
   known failure modes (e.g. spam submits inflating form counts), and the
   monitoring query that would detect the proxy decoupling from the outcome.
5. Write PROXY-REPORT.md. Flag any cohort where no candidate correlates —
   those cohorts get engagement guardrails only, not optimization targets.
```
