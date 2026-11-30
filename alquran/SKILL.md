---
name: alquran
description: Quran.com Cloud API: available editions, surah, ayah and juz text. Keyless. Example edition: en.asad (Saheeh International). Use when a task needs Alquran data.
---

# Alquran

Topics: quran, islam, religion, text, editions.

Field guide for Alquran: 4 endpoints — Quran.com Cloud API: available editions, surah, ayah and juz text.

## When to use this skill

- The task needs alquran data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/editions` | Available Quran editions/translations. Filter by language e.g. en | no |
| `GET /v1/surah/{number}` | Full surah text. edition e.g. en.asad | yes: number, edition |
| `GET /v1/ayah/{reference}` | Single ayah. reference format surah:ayah e.g. 2:255 | yes: reference, edition |
| `GET /v1/juz/{number}` | All ayahs in a juz (1-30). edition e.g. en.asad | yes: number, edition |

## Example calls

### GET /v1/editions
```bash
curl "https://api.alquran.cloud/v1/edition"
# also pass as query params: language
```

### GET /v1/surah/{number}
```bash
curl "https://api.alquran.cloud/v1/surah/2/en.asad"
```

### GET /v1/ayah/{reference}
```bash
curl "https://api.alquran.cloud/v1/ayah/2%3A255/en.asad"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/editions` — upstream cache TTL ~60min
- `GET /v1/surah/{number}` — upstream cache TTL ~60min
- `GET /v1/ayah/{reference}` — upstream cache TTL ~60min
- `GET /v1/juz/{number}` — upstream cache TTL ~60min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
