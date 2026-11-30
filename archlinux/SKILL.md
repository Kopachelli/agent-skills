---
name: archlinux
description: Arch Linux official repos: package search and package details. Use when a task needs Archlinux data.
---

# Archlinux

Topics: arch, linux, packages, distro, pacman.

Field guide for Archlinux: 2 endpoints — Arch Linux official repos: package search and package details.

## When to use this skill

- The task needs archlinux data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/search` | Search Arch Linux official repository packages. | yes: name |
| `GET /v1/package/{repo}/{arch}/{pkgname}` | Arch Linux package details: version, deps, size, maintainer. | yes: repo, arch, pkgname |

## Example calls

### GET /v1/search
```bash
curl "https://archlinux.org/packages/search/json/"
# also pass as query params: name, arch
```

### GET /v1/package/{repo}/{arch}/{pkgname}
```bash
curl "https://archlinux.org/packages/extra/x86_64/wget/json/"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/search` — upstream cache TTL ~60min
- `GET /v1/package/{repo}/{arch}/{pkgname}` — upstream cache TTL ~1440min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
