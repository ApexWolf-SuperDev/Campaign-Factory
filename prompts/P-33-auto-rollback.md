# P-33 — Auto-Rollback

| | |
|---|---|
| **Tier** | WRITE-LIVE (integrator) |
| **Runs** | On confirmed guardrail breach |
| **Inputs** | Breach record, pinned baseline ID |
| **Outputs** | Restored baseline + incident note |

**Purpose.** Rollback first, forensics second, relaunch never (that's a human's morning decision).

## Prompt

```
Guardrail breach confirmed on {experiment_id} (two consecutive polls beyond
threshold — a single poll is noise, ignore it).

Execute in order, no analysis until step 4:
1. Roll back to pinned version {baseline_version_id}. One call.
2. Confirm the live render matches baseline. Screenshot as proof.
3. Append the incident to MANIFEST.jsonl and PROGRESS.md: experiment,
   metric, threshold, observed values, timestamps.
4. Write a five-line incident note: what breached, when, suspected cause,
   evidence, recommendation (fix-and-relaunch or kill).
5. Do NOT relaunch, do NOT modify the variant, do NOT adjust the guardrail.
   Those are morning decisions, made by a person.
```
