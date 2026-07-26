# P-07 — Component Refactor

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Build phase, per component from the audit queue |
| **Inputs** | `COMPONENT-AUDIT.md` entry, design tokens |
| **Outputs** | Staged refactored component + migration notes |

**Purpose.** Rewrites a non-ready component into a variant-capable one, in the workspace, behind the same QA gates as any variant.

## Prompt

```
Refactor component {component_name} per its COMPONENT-AUDIT.md entry into a
factory-ready version, staged in the experiment workspace.

Requirements: every visible string moved to a field; variant slots for the
axes the audit flagged; analytics attributes emitting component + variant
IDs; all styling via published design tokens (zero raw values); locale
handling delegated to the platform, never branched in the component.

Constraints: the default rendering must be pixel-equivalent to the current
production component at 390/768/1440 — prove it with side-by-side
screenshots. Write MIGRATION.md covering field mapping and rollout order.
The refactor ships through the full 03-QA-PROTOCOL.md like any variant. If
pixel-equivalence is unreachable in 3 rounds, stop and file to REDO-QUEUE.md
with the diff screenshots — a human decides whether the delta is acceptable.
```
