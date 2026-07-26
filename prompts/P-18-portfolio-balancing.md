# P-18 — Portfolio Balancing

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Weekly, before the human portfolio gate |
| **Inputs** | `hypotheses.json` (passed), caps from `04-GUARDRAILS.md` |
| **Outputs** | `PORTFOLIO-PROPOSAL.md` |

**Purpose.** Shapes the week's launch candidates into a portfolio rather than a pile: mix, coverage, risk, and slot budget.

## Prompt

```
From hypotheses with status "queued", assemble this week's launch proposal
for human approval:

- Respect the caps: max {global_cap} concurrent global, {market_cap} per
  market, and the open slots implied by currently-live experiments.
- Mix: ~70% incremental / ~30% structural across the proposed set — not per
  cohort, across the portfolio.
- Coverage: no single cohort family absorbs more than a third of the slots;
  cohorts untouched for 60+ days get priority at equal score.
- Conflicts: run P-19 across the proposed set; drop or stagger anything it
  flags.
- For each proposed launch: hypothesis one-liner, predicted effect, runtime,
  the guardrails it will run under, and what we learn if it LOSES. A test
  that teaches nothing when it loses is a weak slot.

Write PORTFOLIO-PROPOSAL.md ordered by score, with the cut line drawn at the
slot budget. The human approves, trims, or reorders — you propose.
```
