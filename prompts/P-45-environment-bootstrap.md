# P-45 — Environment Bootstrap

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Day 1, once |
| **Inputs** | Credentials (env), repo files |
| **Outputs** | Initialized `factory/` + `BOOTSTRAP-REPORT.md` |

**Purpose.** Stands up the working directory, validates every connection, and refuses to declare readiness it hasn't verified.

## Prompt

```
Bootstrap the factory working directory:

1. Create the layout per README.md: state files, experiments/, logs/. Copy
   in 03-QA-PROTOCOL.md and 04-GUARDRAILS.md; verify both are readable and
   quote their first lines back as proof you read the real files.
2. Verify connections, each with a real read: warehouse (one partition-
   pruned query per read-layer view), MCP (list tools; confirm the canary
   item exists), and confirm NO write credential exists outside the roles
   defined in 01-SETUP.md.
3. Verify secrets hygiene: no token appears in any file in the working
   directory, including this session's logs.
4. Seed MANIFEST.jsonl with a bootstrap record: versions, connection
   checks, timestamps.
5. Write BOOTSTRAP-REPORT.md: what was verified, what failed, what is
   READY vs BLOCKED. Do not mark READY anything you could not positively
   verify — "should work" is BLOCKED with optimism.
```
