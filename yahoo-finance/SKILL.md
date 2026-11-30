---
name: yahoo-finance
description: Yahoo Finance unofficial public endpoints: OHLC chart data, symbol search and sparkline data for equities/ETFs/crypto pairs. Use when a task needs Yahoo Finance data.
---

# Yahoo Finance

Topics: yahoo, finance, markets, stocks, ohlc, crypto.

Field guide for Yahoo Finance: 3 endpoints — Yahoo Finance unofficial public endpoints: OHLC chart data, symbol search and sparkline data for equities/ETFs/crypto pairs.

## When to use this skill

- The task needs yahoo finance data: lookups, filtered queries, bulk extracts, or monitoring.
- You need to pick the right endpoint and parameters before writing the actual query — this reference saves trial-and-error.
- You are building an agent workflow that consumes this data source repeatedly and needs correct caching and pagination behavior.

## Endpoint reference

| Endpoint | What it returns | Required params |
|---|---|---|
| `GET /v1/chart/{symbol}` | Yahoo chart endpoint: OHLCV/quote time series for a symbol. | yes: symbol |
| `GET /v1/search` | Yahoo finance symbol/news search. | yes: q |
| `GET /v1/spark` | Yahoo sparkline close-price data for one or more symbols. | yes: symbols |

## Example calls

### GET /v1/chart/{symbol}
```bash
curl "https://query1.finance.yahoo.com/v8/finance/chart/AAPL"
# also pass as query params: range, interval
```

### GET /v1/search
```bash
curl "https://query1.finance.yahoo.com/v1/finance/search"
# also pass as query params: q, quotesCount, newsCount
```

### GET /v1/spark
```bash
curl "https://query1.finance.yahoo.com/v8/finance/spark"
# also pass as query params: symbols, range, interval
```

## Query patterns that work

1. **Start narrow, then widen.** Filter by the most selective parameter first (ID, date, geo) before adding secondary filters — most of these APIs time out or truncate on broad queries.
2. **Cache aggressively.** Reference data (boundaries, catalogs, static attributes) changes rarely; check the cache TTL hints below before re-fetching.
3. **Handle empty results explicitly.** Public-data APIs return empty arrays for valid-but-no-data queries — distinguish that from errors before retrying.
4. **Respect rate limits.** These are public-sector APIs with polite-use expectations; batch requests and back off on 429s.

## Cache & freshness hints

- `GET /v1/chart/{symbol}` — upstream cache TTL ~5min
- `GET /v1/search` — upstream cache TTL ~5min
- `GET /v1/spark` — upstream cache TTL ~5min

## Known limitations

- Coverage is whatever the upstream public API exposes — gaps in the source data are not fixable at this layer.
- Some endpoints require jurisdiction-specific identifiers (FIPS codes, dataset IDs) — discover them via the catalog/search endpoints first.
- Responses are the upstream API's native format; normalize before comparing across sources.

## Anti-patterns

- Do NOT scrape HTML portals when the API endpoint exists — it is faster, stable, and allowed.
- Do NOT retry identical failing queries in a tight loop — public APIs rate-limit aggressively.
- Do NOT assume US-format dates or units for non-US portals — check the parameter descriptions.
