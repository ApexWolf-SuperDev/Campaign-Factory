# P-14 — Anomaly Triage

| | |
|---|---|
| **Tier** | READ |
| **Runs** | On any severe signal, before it becomes a hypothesis |
| **Inputs** | A severe signal from `signals.jsonl` |
| **Outputs** | Triage verdict appended to the signal |

**Purpose.** Separates 'the site is broken' from 'the site could be better'. Breakage outranks optimization, always.

## Prompt

```
Signal {signal_id} exceeded severity threshold. Before anyone hypothesizes
about it, triage it:

1. Reproduce: query the underlying view directly; confirm the number is real
   and not a pipeline artifact (check freshness, partition completeness,
   SRM-style asymmetries in the source data).
2. Classify: BREAKAGE (something stopped working — errors, broken form,
   vitals collapse, tracking loss) vs BEHAVIOR (people are choosing
   differently).
3. If BREAKAGE: this is not an experiment candidate. Write an incident note
   with evidence and the narrowest reproduction, flag it URGENT in the
   digest, and mark the signal triaged-incident. The factory does not A/B
   test its way around a broken form.
4. If BEHAVIOR: attach the evidence trail (queries, segments, timeline) and
   pass to Hypothesize.
5. If irreproducible: mark triaged-artifact with the disproof query, and
   note the false-positive pattern in sense-notes.md so P-13 tightens.
```
