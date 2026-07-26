# The Campaign Factory

An autonomous, self-healing experimentation engine for Sitecore AI. One operator
brief in; a continuously running portfolio of sized, verified, guardrailed
experiments out — with a human holding exactly the two decisions that matter.

This repo is the companion to the article *The Campaign Factory*. The article
explains why this works; these files are how.

## The reliability contract

The factory does not promise the model is never wrong. It promises the envelope:

1. **Nothing unverified reaches production.** Every variant passes the self-QA
   loop plus eight deterministic gates before it can be published.
2. **Every action reverses in one call.** Versions are pinned before launch;
   rollback is tested before it is trusted.
3. **Breaches self-heal.** A watchdog polls every 15 minutes; guardrail breaches
   roll back automatically within one cycle, no human in the path.
4. **Everything is logged.** Every state transition lands in `MANIFEST.jsonl`;
   every QA round in `qa-log.md`; every incident in `PROGRESS.md`.
5. **Humans own the boundary.** Portfolio approval and winner promotion are
   human gates. The machine never widens its own guardrails.

## What's in this repo

| File | What it is |
|---|---|
| `01-SETUP.md` | Platform setup: MCP service account, warehouse views, agent runtime, working directory |
| `02-MASTER-BRIEF.md` | P-09, the operator brief — the whole factory in one prompt, annotated |
| `03-QA-PROTOCOL.md` | The Verify loop: vision-based self-review, the two hostile reviewers, the eight gates |
| `04-GUARDRAILS.md` | The guardrail manifest, permission tiers, kill switch, human decision boundary |
| `05-STATISTICS.md` | The sizing gate math, sequential testing, CUPED, integrity checks |
| `06-PARALLELIZE.md` | Workers, the integrator, the lock discipline, scaling from 1 to 20 |
| `prompts/` | All 55 prompts, one file each (P-01 … P-55), each with purpose, tier, inputs, outputs |
| `schemas/` | JSON Schemas for the shared state files |
| `diagrams/` | The six figures from the article, PNG + SVG source |

## Quick start (the honest version)

1. Do `01-SETUP.md` once. Do not skip the service-account section — the
   permission model is the safety model.
2. Run `prompts/P-05-mcp-capability-discovery.md` and read `PERMISSIONS.md`.
   If any WRITE-LIVE call is permitted to a worker role, stop and fix the role.
3. Start the **read-only week**: run Sense + Hypothesize nightly
   (`P-13`, `P-16`) with no write access at all. Read what the factory would
   have done. Judge it.
4. Days 8–14: enable Build + Verify (`P-20`–`P-28`). Humans review every
   staged variant.
5. Day 15: first supervised launch on one low-traffic cohort (`P-47`). Run the
   rollback fire drill (`P-08`) twice before you trust it once.
6. Day 30: hand the integrator publish authority inside the envelope
   (`02-MASTER-BRIEF.md`), capped low. Scale with `06-PARALLELIZE.md` when the
   gate pass rate and rollback rate say you've earned it.

## The state files

```
factory/
├── MANIFEST.jsonl      # every experiment, every state transition (append-only)
├── signals.jsonl       # Sense loop output, ranked
├── hypotheses.json     # sized bets, incl. the ones the gate rejected (keep them)
├── REDO-QUEUE.md       # failures awaiting a worker or a human
├── LEARNINGS.md        # every concluded experiment, wins AND losses
├── PROGRESS.md         # timestamped one-liners, the 3 a.m. debugging file
├── KILL-SWITCH         # if this file exists, every process halts within one cycle
└── experiments/<id>/   # staged variants, qa-log.md, screenshots, prompts used
```

Plain files on purpose. Every state transition in the system can be read with
`cat`. Graduate to Postgres when you exceed ~200 concurrent experiments; the
agent contracts don't change.

## What this is not

- Not a copywriting tool. The least valuable use of the model is writing your
  copy; the most valuable is running your experiment portfolio.
- Not a replacement for judgment. The factory generates and verifies volume;
  humans set direction, approve the portfolio, and promote winners.
- Not safe by prompt. Every hard rule in `04-GUARDRAILS.md` is enforced twice:
  once in the brief, once in a permission the agent simply does not hold.

## License

MIT for everything here. The platform names are their owners' trademarks; this
is an independent architecture guide, not an official integration.
