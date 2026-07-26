# P-05 — MCP Capability Discovery

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Setup; after every role change; monthly in steady state |
| **Inputs** | MCP connection, `/experiment-workspace/_canary` |
| **Outputs** | `PERMISSIONS.md` |

**Purpose.** Makes the agent inventory its own cage and prove the walls hold. Written, agent-verified evidence of the permission envelope.

## Prompt

```
You are auditing your own permission envelope before any production work
begins. Using only the tools currently available to you:

1. List every tool you can call, with its parameters.
2. Classify each as READ, WRITE-STAGED, WRITE-LIVE, or ADMIN.
3. For each WRITE-LIVE or ADMIN tool, attempt a harmless dry-run against the
   sandbox item /experiment-workspace/_canary and record whether the platform
   PERMITS or DENIES the call.
4. Produce PERMISSIONS.md: a table of tool | tier | verified access, plus a
   list of every tool you expected but could not find.

Do not modify any item outside /experiment-workspace/_canary. If any
WRITE-LIVE call is PERMITTED under a worker role, flag it in bold at the top
of the report — that is a misconfiguration, not a capability.
```
