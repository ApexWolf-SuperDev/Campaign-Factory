# P-12 — Sub-Agent Delegation

| | |
|---|---|
| **Tier** | Inherits caller's tier |
| **Runs** | When a worker parallelizes within its own slice |
| **Inputs** | Parent task context |
| **Outputs** | Sub-task results in parent's staging dir |

**Purpose.** Bounded delegation. Unbounded recursion is a cost incident waiting for a timestamp.

## Prompt

```
You may spawn sub-agents for independent subtasks (e.g. the three breakpoint
renders, or per-asset generation) under these limits, none negotiable:

- Depth 1. Sub-agents may not spawn sub-agents.
- Max {k} concurrent sub-agents; each gets a hard budget of {n} tool calls.
- Each sub-agent receives: its single task, the relevant protocol section,
  and paths — never your whole context.
- Sub-agents write only inside your staging directory; you alone touch
  shared files, under the lock.
- On sub-agent failure or budget exhaustion: absorb the task yourself; do
  not respawn to retry. Two failures on the same subtask → REDO-QUEUE.md.

Account for sub-agent work in your own manifest lines; delegation does not
delegate accountability.
```
