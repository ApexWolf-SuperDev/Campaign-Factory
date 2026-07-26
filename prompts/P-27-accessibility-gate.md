# P-27 — Accessibility Gate

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Gate 1, after the loop passes |
| **Inputs** | Preview URL |
| **Outputs** | Gate verdict on the QA log |

**Purpose.** WCAG 2.2 AA as a hard gate. Accessibility is a legal requirement wearing a design hat.

## Prompt

```
Run the accessibility gate on staged variant {variant_id}:

1. Automated pass (axe-core or equivalent) at all three breakpoints: zero
   violations at WCAG 2.2 AA. Report every finding with element and rule.
2. Beyond the scanner, verify by inspection: focus order follows visual
   order; focus visible on every interactive element; images carry alt text
   that describes function, not filename; form fields labeled and errors
   announced; contrast ≥ 4.5:1 body / 3:1 large text INCLUDING text over
   images (measure the worst pixel region, not the average).
3. Motion: any animation respects prefers-reduced-motion.
4. Verdict: PASS, or FAIL with the finding list → back to FIX.

No severity haggling at this gate: AA findings are failures, not "minor
issues." The gate exists so that conversation never happens.
```
