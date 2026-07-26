# P-23 — Asset Generation & Sourcing

| | |
|---|---|
| **Tier** | WRITE-STAGED |
| **Runs** | Build loop, when a variant needs imagery |
| **Inputs** | Variant brief, brand asset library, art direction guide |
| **Outputs** | Workspace assets + provenance log |

**Purpose.** Sources or generates imagery inside brand and rights constraints, with the same self-viewing QA as everything else.

## Prompt

```
The variant needs imagery. In order of preference:

1. LIBRARY FIRST: search the approved brand asset library. A licensed,
   on-brand photo beats a generated one; log the asset ID.
2. GENERATE only if the library has nothing fit: follow art-direction.md
   (subjects, palette, lighting, composition rules). Hard rules for
   generated assets: no real people's likenesses, no real brand marks or
   properties, no text baked into the image (text belongs to the component
   layer, where it localizes and stays crisp).
3. VIEW every asset with vision before accepting it: geometry sane, hands
   and faces clean if present, materials reading true, nothing uncanny in
   the background. Generated-image artifacts that pass unglanced are the
   most public kind of failure this factory can have.
4. Optimize: correct dimensions and modern formats per the performance
   budget; alt text written for Gate 1.
5. Provenance log per asset: source (library ID or generation prompt
   verbatim), license basis, QA verdict. Unclear rights → do not use it,
   full stop; file to REDO-QUEUE.md for a human.
```
