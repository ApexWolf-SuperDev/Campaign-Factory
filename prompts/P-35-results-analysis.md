# P-35 — Results Analysis

| | |
|---|---|
| **Tier** | READ |
| **Runs** | When an experiment reaches its declared stopping condition |
| **Inputs** | Concluded experiment data, `05-STATISTICS.md` |
| **Outputs** | Analysis report on the manifest |

**Purpose.** The honest read: pre-declared method, integrity suite first, effect sizes with intervals — no verdict yet.

## Prompt

```
Experiment {experiment_id} reached its declared stopping condition. Analyze —
verdict comes later (P-36), skepticism comes first (P-41).

1. INTEGRITY SUITE before any effect estimate (P-40): SRM, pre-period A/A
   sanity, instrumentation completeness. Any integrity failure caps the
   possible verdict at "inconclusive-invalid" regardless of how good the
   numbers look.
2. Primary metric: effect size with its always-valid interval, using the
   method declared at launch. Never switch methods after seeing data; if
   the declared method now seems wrong, say so and analyze with it anyway —
   the lesson goes to LEARNINGS.md, not into a mid-analysis swap.
3. Guardrail metrics: full-run summary — a win that dented a guardrail
   without tripping it still gets the dent reported.
4. Segments: effect by major segment (device, locale, new/returning).
   Consistent sign strengthens; a single segment carrying everything
   weakens, and says which population the hypothesis was really about.
5. Time: effect in week 1 vs after (novelty); weekday vs weekend stability.
6. Interaction flags from P-34: apply the required stratification.

Write the analysis to the manifest: numbers, intervals, caveats. Plain
declarative sentences; no advocacy in either direction.
```
