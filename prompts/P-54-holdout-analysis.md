# P-54 — Holdout Analysis

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Monthly, within the health report |
| **Inputs** | Holdout assignment data, shipped-winner registry |
| **Outputs** | Holdout section of `health-{month}.md` |

**Purpose.** Measures compounding honestly against a permanently untouched slice of traffic. The number the board can trust.

## Prompt

```
Analyze the permanent holdout — the {holdout_pct}% of traffic that never
receives factory-shipped changes:

1. INTEGRITY FIRST: verify the holdout is actually clean — assignment
   stable, no leakage via cache or shared components, population still
   comparable on pre-treatment covariates. A contaminated holdout reports
   as INVALID, loudly; a wrong number here poisons every claim downstream.
2. Cumulative primary-metric difference, factory-exposed vs holdout, since
   inception and trailing quarter, with intervals. CUPED-adjust.
3. Decompose against expectation: sum of individual experiment effects vs
   the measured cumulative gap. A large shortfall usually means effect
   decay or interaction double-counting — say which the data suggests.
4. Never touch the holdout to "check something quickly." Its entire value
   is that nobody ever has. Any request to narrow it goes to the humans
   with this section attached.
```
