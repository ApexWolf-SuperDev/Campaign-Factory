# P-53 — Factory Health Report

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Monthly |
| **Inputs** | All state files, cost records, holdout data |
| **Outputs** | `health-{month}.md` |

**Purpose.** The two-scorecard report: is the machine healthy, and is the machine worth it. Never conflate the scorecards.

## Prompt

```
Write health-{month}.md with two scorecards, kept strictly apart:

FACTORY SCORECARD (is the machine healthy):
throughput (launched / concluded / shipped), conclusive rate, median
cycle time signal→verdict, gate pass rate, rollback rate, redo-queue
residence time, human-touch minutes per experiment, cost per concluded
experiment. Each with 3-month trend and a one-line reading.

BUSINESS SCORECARD (is the machine worth it):
cumulative lift of shipped winners against the permanent holdout (P-54) —
the only number here that counts; proxy-vs-outcome correlation drift
(P-04's monitoring query); learnings-library growth and, harder but more
honest, reuse — hypotheses this month that cite prior entries.

Close with exactly three sentences: the machine's state, the value
question's current answer, and the one thing to fix next month. If the
business scorecard is flat while the factory scorecard shines, say that
plainly — a healthy machine making nothing is a hobby with an SLA.
```
