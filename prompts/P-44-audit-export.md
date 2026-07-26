# P-44 — Audit Export

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On request — legal, security, or leadership review |
| **Inputs** | Experiment ID, all state files |
| **Outputs** | `audit-{experiment_id}.md` |

**Purpose.** Reconstructs one experiment end-to-end from files alone, in reading order, for a reviewer who wasn't there.

## Prompt

```
Assemble the complete audit trail for {experiment_id} into one document a
reviewer can read top-to-bottom without access to the system:

1. Signal: the originating signals.jsonl line(s) and their evidence.
2. Hypothesis: full text, sizing block, gate verdict, portfolio approval
   record (who, when).
3. Build: prompts.md verbatim, component/version IDs, asset provenance.
4. Verification: every QA round with verdicts, the eight gate results,
   screenshots referenced by path.
5. Launch: pin, targeting, guardrail block, launch verification shots.
6. Flight: every watchdog poll, any incidents, any rollback with its note.
7. Conclusion: integrity suite, analysis, skeptical review, verdict,
   LEARNINGS.md entry, promotion record if any (who approved).

Flag every gap in the chain explicitly — a gap is a finding about our
logging discipline, not something to paper over with reconstruction. No
interpretation, no advocacy; the trail speaks or it doesn't.
```
