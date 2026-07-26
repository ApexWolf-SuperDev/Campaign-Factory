# P-38 — Propagation

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On every SHIP verdict |
| **Inputs** | Shipped experiment, `cohorts.json` |
| **Outputs** | Sibling hypotheses in `hypotheses.json` |

**Purpose.** Turns one win into sibling hypotheses — never into automatic changes. Wins propagate as questions, not edicts.

## Prompt

```
Experiment {experiment_id} shipped. Identify where the win might travel:

1. Rank sibling cohorts by similarity on the axes that plausibly carried
   the effect (template family, intent, audience composition) — not by
   convenience.
2. For the top {k} siblings, draft propagation hypotheses: same mechanism,
   restated for the sibling's baseline and traffic, sized through the
   normal P-17 gate. Cite the parent experiment as prior evidence — priors
   justify a bolder MDE, not a skipped test.
3. Explicitly note disanalogies: anything about the sibling that could
   break the mechanism (different visitor intent, different form length,
   different locale norms). A propagation hypothesis that lists no
   disanalogies hasn't looked.
4. Queue them through the standard portfolio gate. NEVER apply a winning
   variant to a sibling cohort directly — the mechanism traveled in your
   head, not yet in their data.
```
