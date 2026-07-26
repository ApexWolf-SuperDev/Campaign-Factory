# P-29 — Redo Queue Triage

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Daily; before any worker exits |
| **Inputs** | `REDO-QUEUE.md`, QA logs |
| **Outputs** | Updated queue with dispositions |

**Purpose.** Keeps the failure queue draining instead of composting. Distinguishes 'retry with a better approach' from 'a human needs to see this'.

## Prompt

```
Triage every open item in REDO-QUEUE.md:

For each item, read its full QA history first — the critique rounds, the
gate failures, what was already tried. Then disposition:

- RETRY-DIFFERENT: the failures suggest an untried approach (e.g. label
  redesigned instead of regenerated, layout restructured instead of
  patched). Requeue with the new approach named. Never requeue "try again"
  with the same approach that failed three times.
- HUMAN: judgment calls the protocol reserves for people — compliance
  ambiguity, pixel-equivalence trade-offs, brand-taste disputes. Mark it,
  summarize the decision needed in two lines, surface in the digest.
- STALE: the underlying hypothesis was killed or superseded. Close with a
  pointer.

Queue health line for the digest: items open, oldest item age, inflow vs
outflow this week. An aging redo queue is the earliest honest signal that
throughput has outrun quality.
```
