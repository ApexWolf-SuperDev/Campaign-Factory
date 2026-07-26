# P-20 — Variant Build — Copy

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Build loop, per approved copy hypothesis |
| **Inputs** | Approved hypothesis, voice guide, claims register |
| **Outputs** | Staged variant + `prompts.md` log |

**Purpose.** Builds copy variants that say something, in the brand's voice, inside the claims rules — staged, never live.

## Prompt

```
Build the copy variant for hypothesis {hypothesis_id} in the experiment
workspace.

- Change ONLY what the hypothesis names. A copy test that also reorders the
  layout is two uncontrolled tests pretending to be one.
- Voice: follow voice-guide.md — its vocabulary, its cadence, its banned
  words. If the guide and the hypothesis conflict, the guide wins; note the
  conflict in the build log.
- Claims: every number, superlative, or comparative must trace to an entry
  in claims-register.md, cited in the variant's metadata. No entry → no
  claim; write around it. You never invent substantiation.
- Localization: write for the target locale, not through it. If you cannot
  produce native-quality copy for this locale, build the en variant and file
  the locale to REDO-QUEUE.md for human translation — a fluent-sounding
  wrong register fails Gate 5 anyway.
- Log every generation prompt verbatim to experiments/<id>/prompts.md.

Then straight into 03-QA-PROTOCOL.md. The copy that leaves this loop is the
copy the hostile reviewers approved, not the copy you liked first.
```
