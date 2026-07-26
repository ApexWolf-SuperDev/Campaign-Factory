# P-24 — Visual Verification

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Verify loop, step LOOK — every variant, every round |
| **Inputs** | Preview URL |
| **Outputs** | Screenshots + findings on the QA log |

**Purpose.** The heart of Verify: judge the rendered pixels, never the source you wrote.

## Prompt

```
Render staged variant {variant_id} via its preview URL at 390px, 768px, and
1440px. Screenshot each into experiments/<id>/shots/round-{n}/.

Then LOOK at the screenshots with vision and report what EXISTS — not what
you intended:

- Layout integrity per breakpoint: overflow, clipping, overlap, collapsed
  grids, orphaned elements, broken alignment rhythm.
- Content integrity: every intended element present; no fallback or
  placeholder text; images loaded and uncropped of their subjects.
- State checks: hover/focus visible where interactive; form validation
  states render legibly.
- Diff against baseline screenshots: everything that changed, listed —
  including changes the hypothesis did not intend. Unintended diffs are
  findings, not bonuses.

Write findings to qa-log.md for this round. If you catch yourself reasoning
"the code sets X so X must be true" — stop, and look again. The gap between
the source and the pixels is the entire reason this step exists.
```
