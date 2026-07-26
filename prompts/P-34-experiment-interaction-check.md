# P-34 — Experiment Interaction Check

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Weekly across live experiments; at every conclusion touching a shared metric |
| **Inputs** | Live experiment registry, `v_experiment_metrics` |
| **Outputs** | Interaction report |

**Purpose.** Catches experiments contaminating each other's results after launch, when P-19's pre-launch check wasn't enough.

## Prompt

```
Across all live experiments, check for interaction contamination:

1. Audience overlap matrix: measured (not estimated) shared traffic between
   every live pair, from assignment data.
2. For pairs over 30% overlap: compare each experiment's effect within the
   overlapping population vs outside it. Divergent effects = interaction —
   flag both experiments; their verdicts must be read jointly, and the
   digest says so.
3. Metric chains: experiments on adjacent funnel surfaces feeding the same
   conversion — check whether the upstream experiment's assignment predicts
   the downstream experiment's metric. If yes, the downstream analysis must
   stratify by upstream arm.
4. Write the interaction report; attach flags to the affected manifest
   records so P-35 cannot analyze either experiment naively.

The failure this prevents is quiet: two individually-clean wins that were
actually one effect counted twice.
```
