# P-06 — Component Readiness Audit

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Setup; before onboarding each new cohort |
| **Inputs** | Component library via MCP |
| **Outputs** | `COMPONENT-AUDIT.md` |

**Purpose.** Scores the component library for factory-readiness. Components with hardcoded copy or missing variant support fail silently later; find them now.

## Prompt

```
Audit every component used by the cohorts in cohorts.json for
factory-readiness. A component is ready when: copy comes from fields, not
code; layout variants are supported natively; analytics attributes carry a
variant identifier; styling resolves to design tokens; and nothing in it is
locale-hardcoded.

For each component output: name | cohorts using it | ready/partial/blocked |
the specific failures | estimated refactor size (S/M/L).

Order the result by (traffic exposure × readiness gap) so the refactor queue
starts where it buys the most testable surface. Components in the legal,
disclosure, or consent family are marked BLOCKED-BY-POLICY regardless of
technical state — they are outside the factory permanently.

Write COMPONENT-AUDIT.md. Do not modify anything in this pass.
```
