---
name: soda-query-cheatsheet
description: SoQL query cheatsheet for Socrata open data portals (data.cityofchicago.org, data.ny.gov, CDC, 85+ more). Use when a task queries any .gov open data API — correct filters, dates, pagination, and the mistakes that silently return wrong data.
---

# SODA Query Cheatsheet

The complete working reference for querying Socrata SODA APIs — the open data platform behind data.cityofchicago.org, data.ny.gov, data.austintexas.gov, data.cdc.gov, and ~85 other government portals. Free, no API key required.

## When to use this skill

- Any task touching a `socrata` / `/resource/<id>.json` URL or a `.gov` open data portal
- You need a filtered query (where/select/order) and want it right the first time
- Results look wrong — missing rows, wrong dates, silent truncation — and you need to know why

## The 60-second version

```bash
# Dataset rows are at /resource/<dataset-id>.json
curl "https://data.cityofchicago.org/resource/crimes.json?\$limit=5"

# The five query parameters that cover 90% of tasks:
#   $select  — which columns (and aggregations)
#   $where   — filter rows
#   $order   — sort
#   $limit   — max rows (default 1000, hard cap 50000)
#   $offset  — pagination
```

## Filters that work vs. filters that silently don't

| Task | Correct SoQL | Wrong version that "works" but lies |
|---|---|---|
| Date range | `where=date between '2024-01-01T00:00:00' and '2024-12-31T23:59:59'` | `where=date > '2024-01-01'` — string comparison on some portals |
| Text match | `where=upper(primary_type) like '%BATTERY%'` | `where=primary_type like '%battery%'` — case-sensitive, misses rows |
| Null check | `where=latitude IS NOT NULL` | filtering client-side after $limit — wrong sample |
| Within radius | `where=within_circle(location, 41.8781, -87.6298, 500)` | pulling everything and filtering locally — hits the row cap |
| In list | `where=type in('A','B','C')` | chained ORs — fine for 2, error-prone for 10 |

## The row-cap trap (most common silent failure)

Default `$limit` is **1000 rows**. If you don't paginate, you get the first 1000 and **no error** — your analysis is silently based on a sample.

```bash
# Correct bulk extraction:
for off in 0 10000 20000 30000; do
  curl "https://data.cityofchicago.org/resource/crimes.json?\$limit=10000&\$offset=$off&\$order=id"
done
# Use a stable $order (the unique id) or pagination order is undefined between pages.
```

Better: aggregate server-side instead of pulling rows.

```bash
# Count by group — one row per group, no pagination needed:
curl "https://data.cityofchicago.org/resource/crimes.json?\$select=primary_type,count(*)&\$group=primary_type&\$limit=5000"
```

## Dates

- Socrata timestamps are ISO 8601 floating (no timezone) — `'2024-06-01T14:30:00'`
- `between` is inclusive on both ends — avoid double-counting boundary rows
- Date truncating functions: `date_trunc_y(date)`, `date_trunc_ym(date)` for grouping by year/month

## Finding datasets in the first place

```bash
# Cross-portal catalog search (free, no key):
curl "https://api.us.socrata.com/api/catalog/v1?q=311+service+requests&domains=data.cityofchicago.org&limit=10"
```

The catalog returns dataset IDs, descriptions, update frequency, and column metadata — query it before guessing dataset IDs.

## Escaping

- Single quotes inside strings are doubled: `where=name='O''Brien'`
- URL-encode `$` as `%24` or quote the URL in your shell — unencoded `$select` gets eaten by bash

## Rate limits and politeness

- No key required for reads; anonymous throttling is per-IP
- App tokens (free registration on any portal) raise limits — one token works across all Socrata portals
- Cache aggressively: most datasets update daily or less

## Beyond this cheatsheet

This covers query mechanics. For the full workflow — discovering which of 88 portals has the data, reading dataset schemas before querying, and cross-portal search from inside an agent — see the free **socrata-mcp** MCP server (`npm install -g socrata-mcp`, on mcprush as "socrata-mcp"). For production-grade pipelines on top of open data, see the **ArcGIS Open Data Portals API** skill on Agensi.
