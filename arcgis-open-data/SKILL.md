---
name: arcgis-open-data
description: Query 17 ArcGIS Hub open-data portals: layers, feature queries, and portal search. Covers 17 deployed portals. Use when a task needs public government or civic open data.
---

# ArcGIS Hub Open Data Query

This skill covers 17 deployed portals: arcgis-anchorage, arcgis-aurora, arcgis-baltimore, arcgis-boise, arcgis-boulder, arcgis-detroit, arcgis-eugene, arcgis-fortcollins, arcgis-gilbert, arcgis-honolulu, arcgis-indympo, arcgis-mesa, arcgis-milwaukee, arcgis-nashville, arcgis-portland, arcgis-sacramento, arcgis-tempe. Each portal exposes the same SODA-style query interface against that jurisdiction's catalog.

Topics: data, arcgis, open-data, government, city, gis, anchorage, alaska.

Field guide for ArcGIS Hub Open Data Query: 61 dataset endpoints across 17 public portals.

## When to use this skill

- The task needs arcgis hub open data query data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/road-closures` | Anchorage road closures (public view) | no |
| `GET /v1/parcels` | Municipality of Anchorage parcels (2014 LUPM) | no |
| `GET /v1/housing-stock` | Anchorage housing stock inventory | no |
| `GET /v1/downtown-projects` | Downtown Anchorage development projects | no |
| `GET /v1/police-incidents` | Aurora IL police incident reports | no |
| `GET /v1/trash-pickup` | Aurora trash pickup schedule locations | no |
| `GET /v1/address-points` | Aurora address points | no |
| `GET /v1/odd-even-parking` | Aurora odd/even parking program street segments | no |
| `GET /v1/bpd-arrests` | Baltimore Police Department arrests (geospatialized table) | no |
| `GET /v1/housing-permits` | DHCD housing and building permits 2019-present | no |
| `GET /v1/vacant-buildings` | Vacant building notices issued by DHCD | no |
| `GET /v1/liquor-licenses` | Baltimore City liquor license holders | no |
| `GET /v1/gun-offenders` | Maryland gun offender registry entries for Baltimore | no |
| `GET /v1/police-calls` | Boise Police Department calls for service | no |
| `GET /v1/police-crimes` | Boise Police Department crime reports (public) | no |
| `GET /v1/public-art` | Boise public art collection locations | no |
| `GET /v1/development-tracker` | Boise planning development tracker projects | no |
| `GET /v1/construction-permits` | Boulder construction permits | no |
| `GET /v1/licensed-contractors` | Boulder licensed contractor registry | no |
| `GET /v1/council-hotline` | Emails submitted to the Boulder City Council hotline | no |
| `GET /v1/buildings` | Detroit building footprints/points with parcel id, year built, sqft, housing units | no |
| `GET /v1/medical-marijuana` | Licensed medical marijuana facilities in Detroit | no |
| `GET /v1/rental-registrations` | Detroit rental property registrations (combined) | no |
| `GET /v1/addresses` | Eugene address points | no |
| `GET /v1/traffic-signals` | Eugene traffic signal inventory | no |
| `GET /v1/fire-hydrants` | Eugene fire hydrant locations | no |
| `GET /v1/flood-zones` | Eugene flood zone boundaries | no |
| `GET /v1/neighborhoods` | Eugene neighborhood boundaries | no |
| `GET /v1/incident-log` | Fort Collins public safety incident log | no |
| `GET /v1/mosquito-traps` | Fort Collins West Nile mosquito trap results | no |
| `GET /v1/openbook-expenses` | Fort Collins detailed OpenBook city expenses | no |
| `GET /v1/employee-pay` | Current-year Fort Collins city employee base pay | no |
| `GET /v1/zoning` | Fort Collins zoning districts | no |
| `GET /v1/community-surveys` | Gilbert community engagement survey responses | no |
| `GET /v1/wa1546-boundary` | Gilbert water agreement WA1546 boundary | no |
| `GET /v1/scf-export` | Gilbert survey data export layer | no |
| `GET /v1/zoning-changes` | Authorized zoning change applications | no |
| `GET /v1/street-centerlines` | Oahu street centerlines | no |
| `GET /v1/hydrography` | Oahu hydrography (streams, water bodies) | no |
| `GET /v1/high-injury-network` | Indianapolis MPO High Injury Network road segments | no |

*(+21 more endpoints in the same pattern)*

## Example calls

### GET /v1/road-closures
```bash
curl "https://services2.arcgis.com/Ce3DhLRthdwbHlfF/arcgis/rest/services/RoadClosures_public_2798310ba88a41f8802d54b19685b6f6/FeatureServer/0/query"
```

### GET /v1/parcels
```bash
curl "https://services2.arcgis.com/Ce3DhLRthdwbHlfF/arcgis/rest/services/Parcels_Oct_2014/FeatureServer/0/query"
```

### GET /v1/housing-stock
```bash
curl "https://services2.arcgis.com/Ce3DhLRthdwbHlfF/arcgis/rest/services/Existing_HSI/FeatureServer/0/query"
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/road-closures` — upstream cache TTL ~15min
- `GET /v1/parcels` — upstream cache TTL ~60min
- `GET /v1/housing-stock` — upstream cache TTL ~60min
- `GET /v1/downtown-projects` — upstream cache TTL ~60min
- `GET /v1/police-incidents` — upstream cache TTL ~15min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
