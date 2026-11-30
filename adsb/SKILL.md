---
name: adsb
description: ADS-B aircraft tracking via api.adsb.lol: aircraft by location radius, hex ICAO24 or callsign. Use when a task needs Adsb data.
---

# Adsb

Topics: aviation, adsb, aircraft, tracking, flights.

Field guide for Adsb: 3 endpoints — ADS-B aircraft tracking via api.adsb.lol: aircraft by location radius, hex ICAO24 or callsign.

## When to use this skill

- The task needs adsb data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/nearby/{lat}/{lon}/{dist}` | Aircraft within a distance (nautical miles) of a lat/lon point | yes: lat, lon, dist |
| `GET /v1/hex/{hex}` | Aircraft by ICAO24 hex identifier | yes: hex |
| `GET /v1/callsign/{callsign}` | Aircraft by callsign | yes: callsign |

## Example calls

### GET /v1/nearby/{lat}/{lon}/{dist}
```bash
curl "https://api.adsb.lol/v2/lat/40.7/lon/-74/dist/25"
```

### GET /v1/hex/{hex}
```bash
curl "https://api.adsb.lol/v2/hex/a02140"
```

### GET /v1/callsign/{callsign}
```bash
curl "https://api.adsb.lol/v2/callsign/UAL1234"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/nearby/{lat}/{lon}/{dist}` — upstream cache TTL ~1min
- `GET /v1/hex/{hex}` — upstream cache TTL ~1min
- `GET /v1/callsign/{callsign}` — upstream cache TTL ~1min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
