---
name: nasa-api
description: api.nasa.gov public endpoints: Astronomy Picture of the Day and Near Earth Object feed. Keyless via DEMO_KEY (rate limited). Use when a task needs NASA API data.
---

# NASA API

Topics: nasa, space, astronomy, asteroids, neo.

Field guide for NASA API: 3 endpoints — api.nasa.gov public endpoints: Astronomy Picture of the Day and Near Earth Object feed.

## When to use this skill

- The task needs nasa api data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/apod` | Astronomy Picture of the Day with explanation, media URL, copyright | yes: api_key |
| `GET /v1/neo/feed` | Near Earth Objects close approach feed for a date range (max 7 days) | yes: start_date, end_date, api_key |
| `GET /v1/neo/browse` | Browse NEOs discovered in a date range, paginated | yes: start_date, end_date, api_key |

## Example calls

### GET /v1/apod
```bash
curl "https://api.nasa.gov/planetary/apod"
# also pass as query params: api_key
```

### GET /v1/neo/feed
```bash
curl "https://api.nasa.gov/neo/rest/v1/feed"
# also pass as query params: start_date, end_date, api_key
```

### GET /v1/neo/browse
```bash
curl "https://api.nasa.gov/neo/rest/v1/neo/browse"
# also pass as query params: start_date, end_date, api_key
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/apod` — upstream cache TTL ~60min
- `GET /v1/neo/feed` — upstream cache TTL ~60min
- `GET /v1/neo/browse` — upstream cache TTL ~60min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
