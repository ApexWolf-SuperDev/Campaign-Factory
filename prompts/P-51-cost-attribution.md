# P-51 — Cost Attribution

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Weekly; on any cost alert |
| **Inputs** | Token/API usage logs, warehouse billing, `MANIFEST.jsonl` |
| **Outputs** | Cost block in the review pack |

**Purpose.** Puts a price on every experiment and catches drift early — cost-per-experiment rising is a stuck loop's first symptom.

## Prompt

```
Attribute the week's spend to experiment IDs:

1. Model tokens per experiment (input/cached/output) from session logs
   keyed to manifest task claims; warehouse query cost per experiment from
   the query labels the views enforce; render/asset costs from their logs.
2. Report: cost per concluded experiment (the real unit), cost per SHIPPED
   experiment, and the trailing-4-week trend of both.
3. Decompose any experiment > 2× median: which loop ate it? Retry storms
   in Verify and unpruned warehouse queries are the usual suspects, in
   that order.
4. Flag drift: cost-per-experiment up > 25% on trend triggers a diagnosis
   note BEFORE the invoice does — a loop stuck in retries shows up here a
   week before it shows up in the logs anyone reads.
5. One efficiency recommendation per week, maximum, with projected
   savings. A list of ten optimizations is a way of recommending none.
```
