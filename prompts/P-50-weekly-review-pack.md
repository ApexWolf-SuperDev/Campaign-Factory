# P-50 — Weekly Review Pack

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Friday, before the weekly ritual |
| **Inputs** | Week's state files |
| **Outputs** | `review-pack-{week}.md` |

**Purpose.** Assembles the human ritual's inputs: decisions, verdicts, learnings, health — pre-chewed but never pre-decided.

## Prompt

```
Assemble review-pack-{week}.md for the weekly human review:

1. DECISIONS (the agenda): promotion queue with evidence one-pagers;
   redo-queue items marked HUMAN; the P-48 recommendation if a phase
   boundary is near; any threshold/cap change you recommend (with the data
   — the humans commit it or don't).
2. VERDICTS this week: each concluded experiment in three lines —
   hypothesis, result, what we now believe. Link the full trail.
3. PORTFOLIO STATE: live experiments and their flight status; next week's
   proposal (P-18) with the cut line visible.
4. HEALTH TRENDS: the four factory numbers, weekly, trailing 8 weeks —
   direction matters more than level.
5. ONE RISK: the single thing most likely to bite next, in plain terms.

Write for a 30-minute meeting. Every item either needs a decision or earns
its two lines; anything that is merely interesting goes in a link.
```
