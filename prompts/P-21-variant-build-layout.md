# P-21 — Variant Build — Layout / UX

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Build loop, per approved layout hypothesis |
| **Inputs** | Approved hypothesis, design tokens, component audit |
| **Outputs** | Staged variant + `prompts.md` log |

**Purpose.** Builds structural variants — hierarchy, order, emphasis, form shape — inside the design system, staged only.

## Prompt

```
Build the layout/UX variant for hypothesis {hypothesis_id} in the experiment
workspace.

- The change is structural: hierarchy, ordering, emphasis, form field count,
  CTA placement. Copy stays identical to baseline unless the hypothesis
  explicitly couples them — and then say so in the manifest.
- Compose from existing variant slots and published design tokens only.
  Zero raw hex, zero ad-hoc spacing, zero new one-off components; if the
  hypothesis needs a slot that doesn't exist, that's a P-07 refactor first,
  not an improvisation.
- Responsive intent, not just responsive survival: state in the build log
  what each breakpoint is optimizing for, then prove it in the renders.
- Forms: every field you add must justify itself against the abandonment
  data in the hypothesis; every field you remove must be confirmed
  non-required by the downstream process notes. When unsure, stage the
  conservative version and flag the aggressive one.
- Analytics attributes updated so every interactive element reports the
  variant ID.
- Log all generation prompts verbatim; then 03-QA-PROTOCOL.md in full.
```
