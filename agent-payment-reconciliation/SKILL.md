---
name: agent-payment-reconciliation
description: Reconcile crypto/stablecoin payments (x402, direct transfers, exchange payouts) into a clean ledger — matching, fees, refunds, dispute handling, audit trail. Use when tracking paid API revenue, reconciling USDC settlements, handling payment disputes, or building a finance-grade record of agent payments.
---

# Agent payment reconciliation

Agent-payment revenue is messy: on-chain settlements, facilitator fees, gas,
partial failures, retries. This skill is the ledger discipline that keeps it
honest. Works for x402 flows and any USDC/crypto receipt stream.

## The ledger model

Three record types, never merged:

| Record | Meaning | Key fields |
|---|---|---|
| **Charge** | A logical paid call the customer intended | charge_id, endpoint, price_usdc, customer, created_at |
| **Settlement** | Actual on-chain movement | tx_hash, chain, from, to, amount, facilitator_fee, settled_at |
| **Adjustment** | Refund, credit, write-off | adjustment_id, charge_id, amount, reason |

Invariant: `sum(settlements per charge) - sum(adjustments) = net revenue`.

## Matching rules

1. Match settlement→charge by payment-payload hash first (x402 gives you this
   for free in `payment-response`), then by (payTo, amount, time-window ±10min)
   for direct transfers.
2. A settlement with no matching charge = **unmatched inflow** — flag daily,
   never silently book it.
3. A charge with no settlement after N hours = **stuck charge** — either
   unpaid (fine) or settled-but-unrecorded (investigate).
4. Amount mismatches (underpayment) — settle nothing, log the attempt,
   return 402 again with correct amount. Never "round" a payment.

## Fees and net revenue

- Facilitator fee is taken in the settlement asset — record gross and net
  separately; do not net at booking time.
- Gas is your cost, not the customer's — track per-chain gas spend separately
  if you self-settle; facilitator-settled flows hide gas in the fee.
- FX: if you ever accept non-stable assets, convert at settlement-time rate
  and store both legs.

## Refunds and disputes

- Refund = on-chain transfer back + Adjustment record linked to the original
  charge. Never edit the original Charge row.
- Dispute window: x402 settlements are final on-chain; your refund policy is
  a business rule layered on top. State it in your catalog/terms.
- Chargebacks don't exist for crypto — the equivalent risk is **fake payment
  proofs**. Only trust facilitator-verified `payment-response`, never a
  customer-supplied tx hash screenshot.

## Daily reconciliation checklist

- [ ] All settlements matched or flagged
- [ ] No charge settled twice (dedup check)
- [ ] Sum(today settlements) − fees = revenue report
- [ ] Unmatched inflows reviewed
- [ ] Stuck charges older than 24h investigated
- [ ] Ledger exported/hashed for audit (tamper-evident log if available)

## Tools

Any append-only store works: SQLite, Postgres, or a Worker+D1 ledger. The
pattern matters more than the engine: immutable rows, hash-chained if you
want verifiability, daily rollup reports.
