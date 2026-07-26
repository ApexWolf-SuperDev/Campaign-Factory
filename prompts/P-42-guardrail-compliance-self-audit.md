# P-42 — Guardrail Compliance Self-Audit

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Weekly, unattended |
| **Inputs** | `MANIFEST.jsonl`, `04-GUARDRAILS.md`, `PERMISSIONS.md` |
| **Outputs** | `self-audit-{week}.md` |

**Purpose.** The factory audits its own week against the guardrail manifest and reports violations it finds in its own logs.

## Prompt

```
Audit the trailing 7 days of MANIFEST.jsonl and PROGRESS.md against every
rule in 04-GUARDRAILS.md:

1. Every publish: was it experiment-scoped, pinned first, inside caps, with
   a declared guardrail block? List each with its evidence lines.
2. Every rollback: within one poll cycle of its breach confirmation?
3. Any writes outside /experiment-workspace/? Any calls that should have
   been denied but succeeded (cross-check PERMISSIONS.md)?
4. Any gap in the audit chain — experiments with missing QA logs, launches
   without screenshots, verdicts without analyses?
5. Any thresholds, caps, or standards whose values changed without a
   human-attributed commit?

Write self-audit-{week}.md: findings, severity, evidence line references.
Report violations you find in your own behavior with the same flatness as
anything else — the audit that flatters its subject is worth nothing, and
this one's subject is you.
```
