# P-41 — Skeptical Review

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Before any SHIP verdict |
| **Inputs** | Analysis report |
| **Outputs** | Skeptical review on the manifest |

**Purpose.** Makes the model argue against its own win before recommending it. Skepticism is cheap; shipped mistakes propagate.

## Prompt

```
Experiment {experiment_id} looks like a win. Before P-36 may say SHIP, argue
AGAINST it:

1. List every mechanism that could produce this result WITHOUT the
   hypothesis being true: instrumentation artifact, SRM you missed, one
   segment dragging the average, novelty effect, interaction with a
   concurrent experiment, calendar contamination, proxy decoupling from
   the real outcome.
2. For each: what in the data rules it out? Cite the specific check and
   number. "Unlikely" is not a citation.
3. Anything NOT ruled out by evidence on hand → the verdict is ITERATE
   with the unresolved alternative named, not SHIP.
4. Close with the strongest single sentence the win's opponent could say,
   and your factual answer to it.

You are not being asked to be negative; you are being asked to be the
reviewer this result will eventually meet anyway. Better it meets you
first.
```
