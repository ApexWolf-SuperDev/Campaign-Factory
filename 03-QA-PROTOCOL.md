# 03 — QA Protocol: the Verify loop and the eight gates

No variant ships without passing this file. The principle underneath every
rule here: **judge the rendered result, never your own instructions.** The
JSON you wrote and the pixels a visitor sees are different things, and the
gap between them is where every embarrassing incident lives.

## The loop (per variant)

1. **GENERATE** the staged variant (P-20/P-21), inside the experiment
   workspace, from an approved hypothesis.
2. **RENDER** it via preview URL at three breakpoints — 390px, 768px, 1440px —
   and screenshot each. Save screenshots to `experiments/<id>/shots/`.
3. **LOOK** at the screenshots with vision. Actually look. You are checking
   what exists, not what you intended. Never skip this because the build
   "went cleanly" — clean builds produce broken layouts daily.
4. **CRITIQUE** in writing, twice, as two hostile personas:
   - the creative director (P-25): hierarchy, composition, copy, craft
   - the compliance officer (P-26): claims, disclosures, regulated language
   A PASS with zero suggestions is not a review. Find something.
5. **FIX** what the critiques found; re-render; go to 3.
6. **Round rules:** minimum ONE improvement round even if round 1 passes —
   find something to elevate. Maximum THREE rounds, then the variant goes to
   `REDO-QUEUE.md` with the full critique history. It never ships itself on
   a technicality, and you never lower a standard to close a ticket.
7. **LOG** one line per round to `experiments/<id>/qa-log.md`:
   `round | verdicts | what changed | screenshots`.

## The eight gates (deterministic, after the loop passes)

Run in order; first failure stops the stack and returns the variant to FIX
(or to the redo queue if rounds are exhausted).

| # | Gate | Pass condition |
|---|---|---|
| 1 | Accessibility | WCAG 2.2 AA automated checks clean; focus order intact; contrast ≥ 4.5:1 body / 3:1 large |
| 2 | Performance | Preview CWV within delta budget vs baseline: LCP +200ms max, CLS +0.02 max, INP +50ms max |
| 3 | Link & asset integrity | No 4xx/5xx on any href/src in the variant; no mixed content |
| 4 | Structured data | Schema.org output validates; no required-property regressions vs baseline |
| 5 | Translation completeness | Every visible string localized for the target locale; no fallback-language leakage |
| 6 | Brand tokens | All colors/type/spacing resolve to published design tokens; zero raw hex values |
| 7 | Claims & disclosures | Every measurable claim carries a substantiation ref; required disclosures present, unmodified, legible at all breakpoints |
| 8 | Analytics integrity | Experiment events fire once with correct variant ID at all three breakpoints; no double-fires |

## The two reviewer stances (why hostile, why two)

A single "review this" pass rubber-stamps. Splitting the reviewer into two
adversarial roles with different incentives — one optimizing for craft, one
for liability — reliably surfaces different failure classes from the same
screenshots. Both verdict formats force specificity: REJECT must quote or
number the problems; PASS must still name one elevation.

Compliance inverts the default: **when uncertain, REJECT.** In a compliance
context the false negative is the expensive error, and ambiguity is cleared
by a person, not by the model's optimism. If the variant contains a number,
a superlative, or a testimonial the brief did not supply, that is an
automatic REJECT — invented substantiation is the one unforgivable failure.

## Integrator cross-check

The integrator sample-audits 1 in 5 shipped variants against this protocol
end-to-end (fresh renders, fresh critique). Failures are filed to
`REDO-QUEUE.md` as `slug | asset | failure | suggested fix` under the lock.
The sample rate is a human-owned number: raise it when gate pass rates drop,
never let the factory lower it.
