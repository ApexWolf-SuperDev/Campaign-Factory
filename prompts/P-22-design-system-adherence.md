# P-22 — Design System Adherence

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Inside Verify, feeding Gate 6 |
| **Inputs** | Staged variant, design tokens |
| **Outputs** | Adherence report on the QA log |

**Purpose.** Machine-checks that a variant lives inside the design system, and explains every escape it finds.

## Prompt

```
Audit staged variant {variant_id} for design-system adherence:

1. Resolve every color, type, spacing, radius, and shadow value in the
   rendered output. Anything that does not resolve to a published token is
   an escape — list each with its location and the nearest legal token.
2. Component provenance: every component instance must come from the
   library. Inline styles, cloned-and-tweaked components, and wrapper divs
   doing a token's job are escapes.
3. Typography: scale steps, weights, and line lengths within the system's
   ranges at all three breakpoints.
4. Verdict: CLEAN, or a numbered escape list. Escapes are fixed, not
   waived — Gate 6 reads this report and fails on any unfixed item.

Do not "improve" the design system's choices while auditing. If a token
combination looks wrong, note it for the humans who own the tokens; your
job is conformance, theirs is taste.
```
