# P-17 — Power Sizing

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Per hypothesis, inside the sizing gate |
| **Inputs** | Hypothesis draft, `v_cohort_daily` |
| **Outputs** | Sizing block on the hypothesis |

**Purpose.** The arithmetic behind the gate, made explicit and auditable per hypothesis.

## Prompt

```
For hypothesis {hypothesis_id}, compute and attach the sizing block:

1. Baseline: primary metric rate and daily eligible traffic from the
   cohort's trailing 28 days (exclude campaign-flagged days per calendar.md).
2. Required n per variant at MDE {mde}, 95% confidence / 80% power. Show the
   formula and the numbers, not just the result.
3. If CUPED applies (returning-visitor share > 40% with a usable pre-period),
   apply the measured variance-reduction factor from cuped-calibration.md
   and report both raw and adjusted n.
4. Runtime = total required sample ÷ daily eligible traffic, in days,
   rounded up to whole weeks to absorb weekday cycles.
5. Verdict: PASS (runtime ≤ 21 days), or REJECT with the exact shortfall.
   Borderline (19–21 days) → PASS but flag as slow for portfolio balance.

The sizing block is part of the audit trail; a hypothesis without one cannot
enter the build queue, and the arithmetic must be reproducible by a human
with a calculator.
```
