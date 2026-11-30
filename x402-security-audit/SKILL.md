---
name: x402-security-audit
description: Security audit checklist for x402 / pay-per-call HTTP payment flows — replay attacks, underpayment, wrong-chain/asset, signature verification, refund abuse, facilitator trust. Use when reviewing a paid API before launch or after a suspicious incident.
---

# x402 security audit

Payment flows are the highest-stakes code in an agent-facing API. This is the
checklist for auditing one — run it before launch and after any incident.

## 1. Payment verification

- [ ] Signature is verified by a **facilitator or local EIP-712 verify** —
      never trust client-declared fields (amount, payTo, asset).
- [ ] `payment-signature` decoded fields are cross-checked against the actual
      request: scheme, network, asset contract, `payTo` = your address,
      amount ≥ quoted price.
- [ ] **Amount check is ≥ or ==, deliberately**: overpayment is fine (settle
      quoted amount, refund or credit excess); underpayment must 402 again.
- [ ] Asset contract address is **pinned**, not resolved by symbol — fake
      "USDC" contracts exist on every chain.
- [ ] Network allowlist enforced — a valid signature on the wrong chain must
      not settle.

## 2. Replay & double-spend

- [ ] Nonce/nonce-space is unique per payment; a settled payload cannot
      authorize a second call.
- [ ] Exactly-once ledger: duplicate payment-signature returns cached result,
      never re-runs handler or re-settles.
- [ ] Expired `maxTimeoutSeconds` payloads are rejected — old signed authorizations
      must not be replayable days later.

## 3. Trust boundaries

- [ ] 402 `accepts` body contains only public payment info — no internal URLs,
      wallet internals, or discount logic.
- [ ] `payment-response` (settlement proof) is returned to the caller — buyers
      need it for their own reconciliation.
- [ ] Your hot wallet key never appears in logs, error messages, or 402 bodies.
- [ ] Rate-limit settlement attempts per IP/signer — payment probing is cheap
      for attackers, expensive for you.

## 4. Refund & abuse paths

- [ ] Handler failure after settlement has a defined path: refund or store
      credit — "paid but got 500" is the #1 dispute generator.
- [ ] Refund endpoint (if any) requires auth and is idempotent — one charge,
      one refund.
- [ ] Partial-failure states are testable: verify succeeds, settle fails —
      what does the client see? (Should be retryable 402, not data.)

## 5. Facilitator risk

- [ ] You know your facilitator's verification guarantees — does /verify check
      on-chain state or just signature shape? (Shape-only = you must verify.)
- [ ] Facilitator downtime policy: queue, fail-open (never — unpaid data leak),
      or fail-closed.
- [ ] You can switch facilitators — keep settlement verification abstracted
      behind one module.

## Severity ranking (fix in this order)

1. Underpayment accepted / wrong payTo / wrong chain settles → direct theft
2. Replay of settled payment → free calls
3. Handler runs before settlement confirmed → unpaid compute
4. Missing payment-response → buyer can't reconcile, disputes
5. Logging sensitive material → key-exposure tail risk

## Evidence to collect during audit

- One real testnet payment end-to-end (signature → verify → settle → response)
- One deliberate underpayment attempt → must 402
- One replayed signature → must return cached result, not re-charge
- Log sample proving no secrets in output
