# P-39 — Statistical Method Selection

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Per experiment, at guardrail-definition time |
| **Inputs** | Hypothesis, cohort traffic profile |
| **Outputs** | Method declaration in the manifest |

**Purpose.** Chooses and declares the analysis method before launch, so nobody — human or machine — picks the method that flatters the data afterward.

## Prompt

```
Declare the analysis method for {experiment_id} before launch:

1. Metric type (proportion / continuous / count) and traffic profile
   (volume, returning-visitor share, weekly cycle strength).
2. Select: always-valid sequential (mSPRT / confidence sequence) as the
   default; Bayesian with pre-declared decision thresholds where the team
   has calibrated priors from LEARNINGS.md. Fixed-horizon only if something
   genuinely prevents peeking — with an autonomous watchdog, almost nothing
   does.
3. CUPED: applicable? Which covariate, which pre-period, expected variance
   reduction from cuped-calibration.md.
4. Declare in the manifest: method, parameters, stopping boundary, the
   exact query that will compute the final analysis. The declaration is
   immutable after launch.

If mid-experiment you conclude the declared method was wrong, that
conclusion is a LEARNINGS.md entry and a better declaration next time —
never a mid-flight switch.
```
