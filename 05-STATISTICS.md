# 05 — Statistics: how the factory stays honest at 60 tests a month

Four experiments a year forgives sloppy statistics. Sixty a month does not:
naive methods at factory speed manufacture false wins mechanically, and you
end up with a program reporting a 40% win rate and delivering zero measurable
lift. Everything in this file exists to prevent that specific outcome.

## 1. The sizing gate (the rule that carries the program)

**Rule:** required sample at the declared MDE (95% confidence / 80% power)
must not exceed the cohort's trailing 21-day eligible traffic. Otherwise the
hypothesis is `rejected_sizing` — before build, before verify, before a slot.

Rough per-variant sample for a proportion metric:

```
n ≈ 16 · p(1−p) / (MDE_absolute)²        # ~95/80 shortcut
```

Example: baseline conversion 3%, MDE 0.5pp absolute →
n ≈ 16 · 0.03 · 0.97 / 0.005² ≈ **18,600 per variant**. If the cohort does
25k eligible sessions in 21 days, a 2-arm test needs ~37k — rejected. Either
pool a wider cohort, raise the MDE honestly, or don't run it.

Two enforcement details that matter:
- The agent is explicitly forbidden from shrinking the MDE to sneak a weak
  idea past the gate (see P-16). MDE comes from business value, not from
  what the traffic can detect.
- Rejected hypotheses are *written down* with reasons. They're the map of
  tests you can't afford — which is itself a strategic document.

## 2. Cohorts: where the sample comes from

Long-tail pages never pass the gate individually. Cohorts
(template × intent × locale × traffic band, built via P-02) pool them: one
variant applied across the group, the group's traffic powering one test.
The trade is heterogeneity — a cohort that mixes genuinely different page
behaviors will wash out real effects. P-02's homogeneity check (variance of
page-level baselines within the cohort) is what keeps cohorts honest.

## 3. Sequential testing (why the factory may look early)

Fixed-horizon tests are invalid the moment anyone peeks — and an autonomous
watchdog peeks every 15 minutes by design. So the factory uses always-valid
methods: **mSPRT / confidence sequences** (or Bayesian posteriors with
pre-declared decision thresholds). Practical consequences:

- The stopping condition is declared *before launch* in the manifest and the
  watchdog merely checks it; the model never invents a stopping reason.
- Guardrail monitoring (is this variant *harming*?) and win evaluation (is
  it *better*?) use separate boundaries; the first is deliberately trigger-
  happy, the second deliberately patient.

## 4. CUPED: free power

CUPED regresses out pre-experiment behavior (the same metric over the prior
2–4 weeks as covariate) and typically cuts variance 20–50% on returning-
visitor-heavy cohorts — which converts directly into more hypotheses passing
the sizing gate. Cheap to implement in the warehouse read layer; do it in
week one, not month six. It helps least on new-visitor cohorts (no
pre-period); the sizing math in P-17 accounts for which case applies.

## 5. Portfolio-level honesty

- **False discovery control:** at portfolio scale, control FDR
  (Benjamini–Hochberg across the month's concluded tests) rather than
  per-test alpha. The digest reports "expected false wins this month" as a
  number — keeping it visible is half the discipline.
- **Interaction hygiene:** P-19/P-34 block same-cohort overlaps outright and
  flag cross-experiment audience overlaps above 30% for staggered launch.

## 6. The integrity suite (P-40, runs on every experiment)

| Check | Catches |
|---|---|
| Sample ratio mismatch (chi-square on assignment counts, daily) | broken bucketing, bot asymmetry, caching bugs — invalidates everything downstream |
| Pre-period A/A on the cohort | broken instrumentation before you burn three weeks |
| Segment consistency (effect sign across major segments) | one segment dragging a fake global win |
| Novelty decay (effect in week 1 vs after) | "wins" that are just curiosity clicks |
| Weekday/weekend stability | day-of-week artifacts in short tests |
| Too-good-to-be-true (>3× predicted effect) | auto-escalates to human review; it's almost always a bug, not a jackpot |

## 7. Reading a result like a skeptic (P-41, before any SHIP verdict)

The verdict prompt requires the model to argue *against* the win before
recommending it: what instrumentation error, segment artifact, or novelty
effect could produce this result without the hypothesis being true, and what
in the data rules each one out? If nothing rules them out, the verdict is
`iterate`, not `ship`. Skepticism is cheap; shipped mistakes propagate.
