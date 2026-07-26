# 01 — Setup: four layers, one afternoon

You need four things wired together before the factory can run:

1. **A composable CMS with an MCP surface** (Sitecore AI / XM Cloud in the
   article; `H-PLATFORM-NOTES` in each prompt marks what changes elsewhere).
2. **A warehouse the agent can query** (BigQuery with the GA4 export in the
   reference build; Snowflake/Redshift work identically at this layer).
3. **An agent runtime** — any frontier model with tool use, vision, and a
   headless execution mode (CLI agent or SDK orchestration).
4. **A working directory** — the shared filesystem that coordinates everything.

## 1. The CMS layer

### The experiment workspace
Create a dedicated branch of the content tree, e.g. `/experiment-workspace/`.
Everything the factory stages lives here. Production content is reachable
read-only. Inside it, create `/experiment-workspace/_canary` — a throwaway item
used by P-05 and P-08 to *prove* permissions and rollback before you trust either.

### The two service accounts (this is the safety model — do not shortcut it)

**`factory-worker`** — held by every worker session:
- READ: content items, versions, layout, analytics views, design tokens
- WRITE: only beneath `/experiment-workspace/`
- Explicitly denied: publish, audience/targeting config, delete, user admin,
  anything under legal/disclosure/consent trees, schema and template edits

**`factory-integrator`** — held by exactly one session:
- Everything `factory-worker` has, plus: publish **to experiments only**,
  audience/geo targeting, traffic allocation, rollback to a pinned version
- Still denied: delete, user admin, legal/disclosure/consent trees, schema,
  billing, full-site publish

Connect the MCP server per your platform's docs, authenticate each session
with its own account, then immediately run `prompts/P-05` and file the output
(`PERMISSIONS.md`) in this repo. Re-run it after every role change. If a worker
session can publish, you do not have a factory; you have an incident schedule.

## 2. The warehouse layer

Do not point the agent at raw event tables. Build a thin, stable read layer —
three or four views the factory consumes, so dashboards and schemas can change
underneath without breaking a single prompt:

- `v_page_daily` — page/date grain: sessions, engagement, conversions, vitals
- `v_cohort_daily` — the same, aggregated to cohort (see `P-02` for cohort
  construction: template × intent × locale × traffic band)
- `v_experiment_metrics` — experiment/variant/date grain for live tests
- `v_funnel_steps` — the micro-conversion chain you validated with `P-04`

Grant the agent's warehouse credential SELECT on these views and nothing else.
Partition by date, cluster by cohort; the Sense loop queries nightly and cost
lives or dies on partition pruning. `P-01` (warehouse reconnaissance) and
`P-03` (signal view generation) write the actual SQL against your real schema.

## 3. The agent runtime

Requirements, in priority order: reliable tool use over long horizons,
instruction adherence deep into context, vision quality good enough to catch a
broken tablet layout in a screenshot, and cheap cached input tokens (the briefs
are long and 85–90% of input is cache-hit in steady state).

Run workers headless (`nohup`/container), the integrator as a supervised
session at first. Every session starts in the working directory and receives
file *paths*, not file contents — the directory is the context.

## 4. The working directory

```
mkdir -p factory/experiments && cd factory
touch MANIFEST.jsonl signals.jsonl hypotheses.json REDO-QUEUE.md LEARNINGS.md PROGRESS.md
cp path/to/repo/03-QA-PROTOCOL.md .
cp path/to/repo/04-GUARDRAILS.md .
```

The two copied files are load-bearing: every brief instructs the session to
read them before doing anything else. `KILL-SWITCH` is *not* created — its
existence is the halt signal (see `04-GUARDRAILS.md`).

## Secrets

- Tokens live in environment variables or a secrets manager, never in prompts,
  never in the working directory, never in `MANIFEST.jsonl`.
- Scope every token to the narrowest role above; set expiry and rotate.
  A never-expiring, broadly-scoped token handed to an autonomous agent is the
  single most common way these systems fail a security review.
- The warehouse credential and the CMS credential are different credentials.

Setup ends when P-05's report shows the walls hold and P-08's fire drill shows
rollback works. Then, and only then, open `02-MASTER-BRIEF.md`.
