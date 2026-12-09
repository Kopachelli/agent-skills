---
name: x402-integration
description: Add HTTP-402 pay-per-call payments (x402 protocol) to any HTTP API — checklist, EIP-712 signing flow, facilitator map, testnet-first rollout. Use when asked to monetize an API per call, integrate x402, accept USDC/crypto payments without accounts, or debug HTTP 402 payment-required responses.
---

# x402 pay-per-call integration

x402 turns any HTTP endpoint into a pay-per-call service: the server returns
`402 Payment Required` with payment instructions; the client signs an EIP-712
authorization; the client retries with a `payment-signature` header; a
facilitator verifies and settles on-chain. No accounts, no API keys, no
subscriptions. Reference implementation: https://github.com/coinbase/x402.

## Decision checklist (answer before writing code)

1. **Asset + network**: USDC on Base (eip155:8453) is the default; Polygon
   (137), Arbitrum (42161), World Chain (480) are common alternates. Offer 2-3
   `accepts` entries, never one — clients pick what they hold.
2. **Price granularity**: quote in USDC atomic units (6 decimals). Per-call
   flat fees work for data endpoints; meter by units (tokens, bytes, rows) for
   variable-cost endpoints.
3. **Facilitator**: Coinbase CDP facilitator (`api.cdp.coinbase.com/platform/v2/x402`)
   is the default; self-hosted facilitators exist. Confirm the facilitator
   supports your chosen networks before launch.
4. **Idempotency**: paid calls MUST be idempotent. Store (payment-hash →
   response) and replay cached responses for duplicate settlements. See
   "exactly-once" note below.
5. **Free endpoints**: keep catalog/health/metadata endpoints free — they are
   how clients discover you.

## Server-side flow

```
client GET /v1/data
  -> server 402 + body {x402Version, accepts:[{scheme:"exact", network, asset, amount, payTo, maxTimeoutSeconds, extra:{name,symbol,decimals}}]}
client signs EIP-712 PaymentPayload{payload:{...}, accepted}
client GET /v1/data + header payment-signature: <base64>
server -> facilitator /verify -> on valid: run handler, /settle, return data + payment-response header
```

Use `@x402/express`, `@x402/hono`, `@x402/next`, or the fetch-middleware for
Workers — do not hand-roll the 402 body; the libs handle scheme versions.

## Client-side flow (for agents)

```ts
import { wrapFetchWithPayment } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm";

const client = new x402Client();
client.register("eip155:*", new ExactEvmScheme(signer));
const paidFetch = wrapFetchWithPayment(fetch, client);
const res = await paidFetch("https://api.example.com/v1/data");
```

## Exactly-once rule (the part everyone gets wrong)

A client may retry after settlement if the response is lost. Without dedup,
you charge twice for one logical call. Minimum viable guard:

- Key: payment payload hash (or `nonce+payTo`).
- Store settlement→result before returning the response.
- On duplicate payment-signature, return the stored result, do NOT re-run the
  handler, do NOT settle twice.
- TTL the store ≥ the longest plausible retry window (24h is safe).

## Rollout

1. Build against a testnet/staging facilitator or a mock facilitator.
2. Dogfood: pay your own endpoint once end-to-end, verify the tx hash.
3. Publish a free catalog endpoint so buyers can discover pricing.
4. Monitor `payment-response` failures; log (never store) signatures for audit.

## Anti-patterns

- Returning 402 without `accepts` (clients can't pay).
- Accepting payment then failing the handler with no refund path.
- One network only — agent wallets live on many chains.
- Putting secrets in the 402 body (it is public by design).
