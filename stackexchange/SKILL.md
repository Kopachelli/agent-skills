---
name: stackexchange
description: Stack Exchange API: search questions, answers, and tag info across sites. Use when a task needs Stack Exchange data.
---

# Stack Exchange

Topics: dev, stackexchange, stackoverflow, qa, search.

Field guide for Stack Exchange: 3 endpoints — Stack Exchange API: search questions, answers, and tag info across sites.

## When to use this skill

- The task needs stack exchange data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/search` | Advanced search across a Stack Exchange site | yes: site, q |
| `GET /v1/questions/{id}/answers` | Answers for a question, sorted by votes by default | yes: id, site |
| `GET /v1/tags/{tag}/info` | Tag info and counts for a Stack Exchange site | yes: tag, site |

## Example calls

### GET /v1/search
```bash
curl "https://api.stackexchange.com/2.3/search/advanced"
# also pass as query params: site, q
```

### GET /v1/questions/{id}/answers
```bash
curl "https://api.stackexchange.com/2.3/questions/11227809/answers"
# also pass as query params: site
```

### GET /v1/tags/{tag}/info
```bash
curl "https://api.stackexchange.com/2.3/tags/python/info"
# also pass as query params: site
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/search` — upstream cache TTL ~5min
- `GET /v1/questions/{id}/answers` — upstream cache TTL ~5min
- `GET /v1/tags/{tag}/info` — upstream cache TTL ~60min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
