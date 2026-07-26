# P-03 — Signal View Generation

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Setup; after warehouse schema changes |
| **Inputs** | `WAREHOUSE-MAP.md`, `cohorts.json` |
| **Outputs** | View DDL + `VIEWS.md` |

**Purpose.** Writes the SQL for the warehouse read layer — the three or four stable views every Sense query consumes, so schemas can change underneath without touching a prompt.

## Prompt

```
Using WAREHOUSE-MAP.md and cohorts.json, write the DDL for the factory's read
layer:

- v_page_daily: page × date grain. Sessions, engaged sessions, primary and
  micro conversions, bounce, scroll depth, LCP/CLS/INP p75.
- v_cohort_daily: identical measures aggregated to cohort_id.
- v_funnel_steps: the micro-conversion chain per cohort per day.
- v_experiment_metrics: experiment_id × variant × date once experiments run.

Rules:
- Partition by date, cluster by cohort_id. Every downstream query must prune.
- No SELECT * anywhere; name every column.
- Exclude the PII columns flagged in WAREHOUSE-MAP.md at the view layer so
  nothing downstream can leak them.
- For each view, include a validation query and its expected shape, and run
  it. A view that hasn't returned rows is a hypothesis, not infrastructure.

Write VIEWS.md documenting each view's grain, columns, and refresh
expectations. These four views are the only warehouse objects any factory
prompt may reference from now on.
```
