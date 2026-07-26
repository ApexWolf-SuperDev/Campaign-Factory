# P-01 — Warehouse Reconnaissance

| | |
|---|---|
| **Tier** | READ |
| **Runs** | Once, during setup; again after schema changes |
| **Inputs** | Warehouse read credential, dataset names |
| **Outputs** | `WAREHOUSE-MAP.md` |

**Purpose.** Maps the actual warehouse before anyone writes a query against an imagined one. Half of all broken Sense loops trace back to skipping this step.

## Prompt

```
You have read access to the analytics warehouse. Before any pipeline work,
map what actually exists — not what the documentation claims.

1. List datasets and tables you can read, with row counts and date ranges.
2. For the event-level tables: enumerate event names, their volumes over the
   trailing 30 days, and which carry page, locale, device, and campaign
   dimensions.
3. Identify the conversion-relevant events (form submits, contact clicks,
   downloads) and trace one real session end-to-end to confirm the join keys
   work.
4. Flag: tables with stale data (>3 days behind), suspiciously low-volume
   events (likely broken instrumentation), duplicate event names, and any
   PII-bearing columns the factory must never select.
5. Write WAREHOUSE-MAP.md: tables, grains, join keys, event dictionary,
   freshness, and a "do not touch" list.

Query cost discipline: sample with date predicates on partitioned columns;
never full-scan an event table to count it.
```
