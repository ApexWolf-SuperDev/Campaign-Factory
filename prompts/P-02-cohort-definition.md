# P-02 — Cohort Definition

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Setup; quarterly review |
| **Inputs** | `WAREHOUSE-MAP.md`, URL inventory, template metadata |
| **Outputs** | `cohorts.json` |

**Purpose.** Collapses thousands of long-tail URLs into dozens of statistically testable cohorts. The single most consequential design input the factory takes.

## Prompt

```
Build the cohort taxonomy the factory will test against. A cohort is a set of
pages sharing: template × visitor intent × locale × traffic band. One variant
applies across the whole cohort; the cohort's pooled traffic powers one test.

1. From the URL inventory and template metadata, propose cohort definitions.
   Target: every page assigned to exactly one cohort; no cohort under 3,000
   eligible sessions per 21 days (below that it can never pass the sizing
   gate — fold it into a neighbor or mark it untestable).
2. Homogeneity check: within each proposed cohort, compute the variance of
   page-level baseline conversion. If the coefficient of variation exceeds
   0.5, the cohort mixes genuinely different behaviors — split it and rerun.
3. For each final cohort write: cohort_id, definition (the four axes),
   page_count, trailing-21-day sessions, baseline primary metric, and the
   maximum MDE detectable in 21 days at 95/80.
4. Output cohorts.json plus a one-page summary: how many pages became how
   many cohorts, and the list of pages you declared untestable, with reasons.

Do not force untestable pages into cohorts to make the coverage number look
better. An honest "untestable" beats a doomed test.
```
