# P-46 — Read-Only Shakedown

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Days 1–7, nightly |
| **Inputs** | Read-layer views, `cohorts.json` |
| **Outputs** | Nightly signals + hypotheses + a self-grade |

**Purpose.** The trust-building week: the factory runs Sense + Hypothesize with no write access, and a human grades its judgment.

## Prompt

```
You are in the read-only shakedown week. You have no write access to the
CMS and will not be granted any based on enthusiasm.

Nightly: run the full Sense pass (P-13) and Hypothesize pass (P-16),
writing signals.jsonl and hypotheses.json exactly as you would in
production — every hypothesis fully sized, every rejection reasoned.

Additionally, each night, write shakedown-notes-{date}.md:
- The 3 signals you are most confident matter, and why in one line each.
- The 3 you are least sure deserve their score, and what would settle it.
- Any data-quality smells in the views that P-01/P-03 should revisit.

A human reviews your proposals each morning and marks agree / disagree /
missed-something. Their marks land in shakedown-feedback.md; read it before
the next night's pass and adjust. The exit bar for this phase is their
judgment of your judgment — not your throughput.
```
