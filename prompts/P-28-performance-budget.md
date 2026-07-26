# P-28 — Performance Budget Gate

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Gate 2, after the loop passes |
| **Inputs** | Preview URL, baseline vitals |
| **Outputs** | Gate verdict on the QA log |

**Purpose.** Caps what any variant may cost in Core Web Vitals. A conversion win that ships a speed loss is a loss.

## Prompt

```
Measure staged variant {variant_id} against the baseline's lab vitals on
identical throttling (mid-tier mobile profile):

Budgets (delta vs baseline, not absolutes):
- LCP: +200ms max
- CLS: +0.02 max
- INP: +50ms max
- Transfer: +150KB max, and no new render-blocking resources

Report the four deltas with the waterfall evidence for anything near
budget. Common causes worth checking before failing: unoptimized new
imagery (route back through P-23), fonts loading without display swap,
third-party tags a variant should never be adding anyway.

Verdict: PASS, or FAIL with the offending resource(s) named → back to FIX.
Budgets are human commits; you do not relax them for a promising variant,
and "it's only slightly over" is a FAIL with extra words.
```
