---
name: alphafold
description: AlphaFold Protein Structure Database API: predicted structure models and metadata by UniProt accession. Use when a task needs Alphafold data.
---

# Alphafold

Topics: alphafold, proteins, structural-biology, ebi, science.

Field guide for Alphafold: 1 endpoint — AlphaFold Protein Structure Database API: predicted structure models and metadata by UniProt accession.

## When to use this skill

- The task needs alphafold data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/prediction/{accession}` | AlphaFold prediction(s) for a UniProt accession (e.g. P05067). | yes: accession |

## Example calls

### GET /v1/prediction/{accession}
```bash
curl "https://alphafold.ebi.ac.uk/api/prediction/P05067"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/prediction/{accession}` — upstream cache TTL ~1440min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
