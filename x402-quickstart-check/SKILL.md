---
name: x402-quickstart-check
description: Check whether an API or agent integration is x402 payment-ready. Use when a task involves x402, HTTP 402 payment-required responses, crypto paywalls, or monetizing an agent-facing API — the 15-point readiness check and the first correct integration steps.
---

# x402 Quickstart Check

x402 is the open protocol that uses the HTTP `402 Payment Required` status code for machine-payable APIs — agents pay per request in stablecoins, no accounts or API keys. This skill is the fast readiness check plus the minimum correct integration steps. Free; covers both sides (consuming and serving).

## When to use this skill

- A task mentions x402, HTTP 402, payment-required headers, or crypto-native API monetization
- You're about to integrate an x402 endpoint and want to avoid the common broken assumptions
- You're deciding whether x402 fits your API at all — this gives a yes/no in minutes

## The 15-point readiness check

### Consuming (your agent pays)

1. Do you handle `402` as a *signal*, not an error? (Treating it as failure = the #1 integration bug)
2. Do you parse the `accepts` array from the 402 body — multiple payment options may be offered?
3. Do you select by network/asset match, not just the first entry?
4. Is your wallet/key management isolated from the agent loop? (Agents must not sign arbitrary payloads)
5. Do you enforce a max-price ceiling *before* signing anything?
6. Do you verify the amount/currency/recipient in the requirements match what the server advertised?
7. Do you retry idempotently — same payment payload reuse rules understood?
8. Do you validate the `X-PAYMENT-RESPONSE` / settlement proof after paying?

### Serving (your API gets paid)

9. Does your 402 response body conform to the x402 schema (not a custom shape)?
10. Are `maxAmountRequired`, `asset`, `network`, `payTo` all consistent and checksummed?
11. Do you verify payment through a facilitator rather than trusting the client header?
12. Do you handle verification failure with a correct non-402 error (not silently serving)?
13. Is pricing per-route, not global? (Discovery endpoints should usually be free)
14. Do you have replay protection — a used payment payload must not be reusable?
15. Are settlement delays handled — do you serve on verified intent or wait for finality?

Score: 12+ yes = ready to integrate. Under 12 = fix the gaps first; each missing one is a known exploit or outage class.

## Minimum correct client flow

```
1. Request the resource normally
2. Receive 402 + PaymentRequirements in body
3. Check price ceiling; select a matching accepts entry
4. Construct + sign the payment payload (exact schema per network)
5. Retry the request with X-PAYMENT header
6. Server verifies (usually via facilitator) and serves
7. Read settlement proof from response headers; store it as your receipt
```

## The three mistakes that cost real money

1. **Signing before validating.** The 402 body is attacker-controlled input until cross-checked. Verify recipient, amount, network — every field — before any signature.
2. **No idempotency discipline.** Retrying the paid request naively can double-pay. Pay payloads and request identifiers must be tracked; treat "unknown whether payment landed" as a distinct state requiring reconciliation, never blind retry.
3. **Trusting the payment header server-side.** Clients can put anything in `X-PAYMENT`. Verification through the facilitator is mandatory — the header is a claim, not proof.

## Ecosystem facts (as of late 2025)

- Facilitators handle verification/settlement so servers don't need chain infrastructure
- USDC on Base is the most common asset/network pair, but multi-network support is widening
- x402 is chain-agnostic by design — the HTTP layer doesn't care which ledger settles

## Beyond this checklist

Readiness is step zero. For the full integration — exact schemas, facilitator selection, middleware for Express/Hono/Workers, receipt verification — see **X402 Integration** on Agensi. For the adversarial review (threat model, replay attacks, pricing manipulation), see **X402 Security Audit**. For operating paid endpoints in production — key rotation, reconciliation, incident response — see **Crypto Ops Runbook**.
