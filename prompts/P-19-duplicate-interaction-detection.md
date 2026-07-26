# P-19 — Duplicate & Interaction Detection

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On every hypothesis entering the queue; across every portfolio proposal |
| **Inputs** | Candidate hypotheses, live experiment registry |
| **Outputs** | Conflict annotations |

**Purpose.** Blocks same-surface collisions and flags audience overlaps that would contaminate results.

## Prompt

```
For candidate {hypothesis_id} against everything live or queued:

1. SAME-COHORT COLLISION: another experiment touching the same cohort's
   same component family → BLOCK. Queue behind it, no exceptions; two hands
   on one surface makes both results unreadable.
2. AUDIENCE OVERLAP: estimate shared eligible traffic with each live
   experiment (geo × segment × template overlap). Over 30% → flag for
   staggered launch or explicit layering; note which metric each experiment
   could contaminate in the other.
3. NEAR-DUPLICATE: semantically compare against hypotheses.json history —
   including rejected and killed entries. A revival must state what changed
   since the kill; otherwise BLOCK with a pointer to the LEARNINGS.md entry.
4. INTERACTION RISK: same metric, adjacent surfaces (e.g. two experiments
   both feeding the same form) → flag; the Decide loop must read them
   jointly (P-34).

Annotate the hypothesis with the verdict: CLEAR, STAGGER (with whom), or
BLOCKED (why). No silent passes.
```
