---
name: weather-gov
description: US National Weather Service API (api.weather.gov): points lookup, active alerts and gridpoint forecasts. Use when a task needs Weather.gov (NWS) data.
---

# Weather.gov (NWS)

Topics: weather, noaa, nws, us-gov, alerts, forecast.

Field guide for Weather.gov (NWS): 3 endpoints — US National Weather Service API (api.weather.gov): points lookup, active alerts and gridpoint forecasts.

## When to use this skill

- The task needs weather.gov (nws) data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/points/{lat}/{lon}` | NWS gridpoint metadata for a lat/lon location | yes: lat, lon |
| `GET /v1/alerts` | Active NWS weather alerts for a lat/lon point | yes: lat, lon |
| `GET /v1/gridpoints/{office}/{grid}` | NWS 7-day forecast for a gridpoint (grid = gridX,gridY from /points) | yes: office, grid |

## Example calls

### GET /v1/points/{lat}/{lon}
```bash
curl "https://api.weather.gov/points/40.7128,-74.0060"
```

### GET /v1/alerts
```bash
curl "https://api.weather.gov/alerts/active"
# also pass as query params: lat, lon
```

### GET /v1/gridpoints/{office}/{grid}
```bash
curl "https://api.weather.gov/gridpoints/OKX/33%2C37/forecast"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/points/{lat}/{lon}` — upstream cache TTL ~60min
- `GET /v1/alerts` — upstream cache TTL ~5min
- `GET /v1/gridpoints/{office}/{grid}` — upstream cache TTL ~30min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
