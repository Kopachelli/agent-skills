---
name: token-economics-for-agents
description: Pricing-model decision framework for agent-facing APIs and digital products — per-call micropayments vs subscriptions vs metering vs free-tier. Use when choosing how to charge for an API, skill, or agent service; comparing x402 per-call vs SaaS subscription revenue.
---

# Token economics for agents

How to charge agents (and the humans running them) for digital goods.
The core insight: **agents have wallets, not credit cards** — friction is
signature cost, not checkout UX. Price for the machine's decision, not the
human's budget.

## The four models

| Model | Best when | Failure mode |
|---|---|---|
| **Per-call micropayment** (x402-style) | Usage is bursty/unknown; buyer is an agent; $0.001–$5/call | Buyer can't predict spend → churns to flat-rate competitor |
| **Subscription / API key** | Predictable heavy usage; human buyer; $5–100/mo | Light users overpay → never convert; heavy users eat margin |
| **Metered billing** | Variable resource cost (tokens, compute, GB) | Billing complexity; surprise bills kill trust |
| **Free + paid tiers** | Discovery matters; you can afford CAC | Free riders; needs real differentiation to convert |

## Decision tree

```
Is the buyer an agent making autonomous calls?
  yes -> per-call or prepaid credit pack (agents can't do monthly billing UX)
  no (human buys for their agent) -> subscription if usage predictable,
        per-call if exploratory

Is cost-per-call roughly constant?
  yes -> flat per-call price
  no (LLM tokens, big compute) -> metered or tiered (fast/pro/max)

Is there a natural "session" of work?
  yes -> bundle: per-session flat fee beats 50 micro-charges
  no -> pure per-call
```

## Hybrid patterns that work

- **Catalog free, calls paid** — pricing/metadata endpoints free; data paid.
  (Every serious x402 seller does this.)
- **Free tier + paid burst** — first N calls/day free, then pay. Converts
  evaluators without giving away the store.
- **Prepaid credits** — agent tops up $5 USDC, draws down per call. Best UX
  for agents: one signature, many calls, predictable ceiling.
- **Tiered quality** — same endpoint, fast/cheap vs pro/expensive models.
  Price on outcome quality, not compute.

## Pricing heuristics

- Anchor against the **alternative**: what does the buyer pay today (API key
  subscription, human time, another provider)? Charge 10–50% of that.
- Micropayment floor: below ~$0.001 the facilitator/settlement overhead and
  buyer UX friction dominate — bundle instead.
- Psychological price points in USDC: $0.01, $0.05, $0.10, $0.50, $1.00 —
  agents parse these instantly.
- Subscription sweet spot for agent tools: $9–29/mo — under a coffee budget,
  over impulse-buy territory.

## Revenue math sanity check

Per-call at $0.01 needs 1,000 calls/day for $10/day. At realistic agent
adoption curves, **subscriptions and credit packs produce steadier revenue
earlier** — per-call shines at scale or for premium endpoints ($1–30/call
dossiers/reports beat $9/mo subscriptions on revenue per user).

## Anti-patterns

- Charging per-call for something the buyer can't preview (they won't pay
  blind — give free metadata/sample first).
- Subscriptions for genuinely sporadic use (a $9/mo tool used twice a month
  gets cancelled).
- One price for everything — tier by value delivered, not cost incurred.
