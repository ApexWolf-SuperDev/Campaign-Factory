# P-31 — Guardrail Definition

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Per experiment, before launch |
| **Inputs** | `v_cohort_daily` history, hypothesis |
| **Outputs** | Guardrail block in the manifest |

**Purpose.** Sets the tripwires from the cohort's own history — wide enough to ignore noise, tight enough to catch harm.

## Prompt

```
Define the guardrails for experiment {experiment_id} from the cohort's own
trailing 28 days:

1. For each guardrail metric (bounce, form starts, error-adjacent exits,
   LCP p75 — plus any the hypothesis names): compute the baseline mean and
   its daily noise band.
2. Set the rollback threshold at baseline − 3σ (or + for
   worse-is-higher metrics), with a floor of 10% relative change —
   whichever is WIDER. Tripwires tighter than daily noise cause rollback
   storms that teach the team to ignore rollbacks, which is worse than no
   watchdog.
3. Breach rule: two consecutive polls beyond threshold. One poll is noise
   by definition.
4. Declare the stopping condition for the SUCCESS metric per
   05-STATISTICS.md (sequential boundary or Bayesian threshold) — success
   evaluation is patient; harm detection is trigger-happy; they are
   different numbers on different metrics.
5. Write the guardrail block to the manifest. After launch it is immutable
   to you: if a guardrail looks wrong mid-flight, that is a rollback-and-
   redefine, never an in-place edit.
```
