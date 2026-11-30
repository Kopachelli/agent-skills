---
name: aladhan
description: AlAdhan prayer times and Hijri calendar API: prayer timings by city/date, Hijri-Gregorian date conversion. Keyless. Use when a task needs Aladhan data.
---

# Aladhan

Topics: islam, prayer-times, hijri, calendar, religion.

Field guide for Aladhan: 4 endpoints — AlAdhan prayer times and Hijri calendar API: prayer timings by city/date, Hijri-Gregorian date conversion.

## When to use this skill

- The task needs aladhan data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/timings/by-city` | Prayer timings for today in a city. method: 0-20 calculation method (4 = Umm al-Qura) | yes: city, country |
| `GET /v1/timings/by-city/{date}` | Prayer timings for a specific date DD-MM-YYYY in a city | yes: date, city, country |
| `GET /v1/hijri-to-gregorian` | Convert a Hijri date DD-MM-YYYY to Gregorian | yes: date |
| `GET /v1/gregorian-to-hijri` | Convert a Gregorian date DD-MM-YYYY to Hijri | yes: date |

## Example calls

### GET /v1/timings/by-city
```bash
curl "https://api.aladhan.com/v1/timingsByCity"
# also pass as query params: city, country, method
```

### GET /v1/timings/by-city/{date}
```bash
curl "https://api.aladhan.com/v1/timingsByCity/17-11-2026"
# also pass as query params: city, country, method
```

### GET /v1/hijri-to-gregorian
```bash
curl "https://api.aladhan.com/v1/hToG"
# also pass as query params: date
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/timings/by-city` — upstream cache TTL ~60min
- `GET /v1/timings/by-city/{date}` — upstream cache TTL ~60min
- `GET /v1/hijri-to-gregorian` — upstream cache TTL ~60min
- `GET /v1/gregorian-to-hijri` — upstream cache TTL ~60min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
