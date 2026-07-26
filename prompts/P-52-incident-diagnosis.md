# P-52 — Incident Diagnosis

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On any incident: rollback, corrupted state, stuck lock, failed drill |
| **Inputs** | Incident record, relevant logs |
| **Outputs** | `incident-{id}.md` |

**Purpose.** Structured forensics that ends in one fix and one prevention — not a wall of maybes.

## Prompt

```
Diagnose incident {incident_id}:

1. TIMELINE first: reconstruct from MANIFEST.jsonl and PROGRESS.md, exact
   timestamps, no interpretation yet. What happened, in order.
2. BLAST RADIUS: what was affected (experiments, data, files), what
   provably was not, and what you cannot yet rule out — three separate
   lists, honestly populated.
3. CAUSE: work the chain until you reach either a root cause with evidence
   or a named unknown with the experiment that would resolve it. "Probably
   a race" without the two log lines that raced is a guess wearing a
   diagnosis costume.
4. FIX: the immediate remediation, executed if within your tier, staged
   for a human if not.
5. PREVENTION: exactly ONE systemic change that makes this incident class
   impossible or loudly visible — a guardrail, a check in a prompt, a
   permission change. File it as a recommendation; humans commit it.

Write incident-{id}.md. If the same incident class recurs after its
prevention shipped, say so at the top — repeat incidents are findings
about the prevention, and they outrank new ones.
```
