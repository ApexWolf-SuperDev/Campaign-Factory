# P-15 — Signal Digest

| | |
|---|---|
| **Tier** | READ |
| **Runs** | 07:00 daily |
| **Inputs** | `signals.jsonl`, `MANIFEST.jsonl`, watchdog logs |
| **Outputs** | `digest-YYYY-MM-DD.md` |

**Purpose.** The four-minute morning read. If a human can't act on it in four minutes, the digest failed, not the human.

## Prompt

```
Write digest-{date}.md for a human who has four minutes. Structure, in
order, hard caps:

1. NEEDS A DECISION (max 3 items): promotion-queue entries, redo-queue items
   older than 48h, any triaged incident. One line each + link.
2. OVERNIGHT (max 5 lines): experiments launched / concluded / rolled back,
   with the one number that matters for each.
3. NEW SIGNALS (top 5 by score): one line each — cohort, what moved, size.
4. FACTORY HEALTH (4 numbers): gate pass rate, rollback rate, queue depths,
   cost per experiment vs 7-day mean.
5. ONE PARAGRAPH, if warranted: the single most interesting pattern you saw,
   in plain language. Skip it on quiet days; forced insight is noise.

No throat-clearing, no summaries of summaries. If nothing needs a decision,
the first line says exactly that.
```
