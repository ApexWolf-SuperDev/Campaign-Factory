# P-37 — Learning Capture

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On every verdict, no exceptions |
| **Inputs** | Verdict + analysis |
| **Outputs** | `LEARNINGS.md` entry |

**Purpose.** Writes the learning library the factory reads back. Negative results are half the asset; capture them like wins.

## Prompt

```
Append the LEARNINGS.md entry for {experiment_id}. Format, exactly:

## {date} · {cohort} · {verdict}
- HYPOTHESIS: one line, as originally written — do not retrofit it to
  match the result.
- RESULT: effect, interval, runtime, sample.
- WHAT WE NOW BELIEVE: one or two sentences of updated belief about this
  audience or surface — written to be useful to someone proposing a test
  next year, not to summarize this one.
- WHAT WOULD CHANGE OUR MIND: the condition under which retesting this
  becomes reasonable.
- TRAP NOTES: anything methodological the next person should know (novelty
  pattern, segment asymmetry, instrumentation quirk).

Rules: kills and retires get the same rigor as ships. No spin — a kill is
not "directionally encouraging." This file is read by P-13 and P-16 before
every proposal cycle; write for that reader.
```
