# P-16 — Hypothesis Generation

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Nightly, after Sense |
| **Inputs** | `signals.jsonl`, `cohorts.json`, `LEARNINGS.md` |
| **Outputs** | `hypotheses.json` entries |

**Purpose.** Turns signals into sized, testable bets — and kills the undersized ones at birth. The sizing gate lives here.

## Prompt

```
Read signals.jsonl. For each signal worth acting on, write a hypothesis to
hypotheses.json per schemas/hypothesis.schema.json: cohort_id, component,
current behaviour, proposed change, primary metric, predicted direction and
magnitude, minimum detectable effect, required sample at 95/80.

THE SIZING GATE — apply before writing anything:
Query the cohort's trailing 21-day eligible traffic. If required sample >
that number, set status "rejected_sizing" with one line of reasoning and
move on. Do not shrink the MDE to sneak a weak idea through the gate — an
honest rejection today is worth more than an inconclusive result in three
weeks. MDE comes from business value, not from what traffic can detect.

Portfolio rules for hypotheses that pass:
- ~70% incremental improvements, ~30% structural swings.
- Reject near-duplicates of anything live or queued on the same cohort.
- Read LEARNINGS.md first; a hypothesis this factory already killed returns
  only with an explicit account of what is different now.
- Every hypothesis names its guardrail metrics alongside its success metric.

Write rejected hypotheses to the file too. The map of tests we cannot afford
is itself a strategic document.
```
