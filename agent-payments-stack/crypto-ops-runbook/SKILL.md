---
name: crypto-ops-runbook
description: Operational security runbook for teams/agents handling crypto wallets and keys — key generation, storage, rotation, spend limits, on-chain verification, incident response. Use when setting up payment wallets, managing private keys for automated systems, or hardening a crypto-paying service.
---

# Crypto ops runbook

For operators who hold or sign with crypto keys — especially automated systems
that sign payments without human review. Paranoid by default; one leaked key
ends the operation.

## Key generation

- Generate keys on the machine that will use them, or in an HSM/KMS — never
  paste a private key through chat, email, or a ticket system.
- Prefer a dedicated **hot wallet** for automated spending: fund it with only
  what it needs (days-to-weeks of float, not treasury).
- Cold storage / multisig for reserves. Hot wallet compromise should cost a
  bounded amount.

## Storage

| Context | Acceptable | Never |
|---|---|---|
| Local dev | env var / `.env` gitignored / secret manager | committed files, shell history, screenshots |
| Server | KMS/Secrets Manager envelope encryption | plaintext env in repo or CI logs |
| Agent runtime | scoped signer (limited balance, allowlisted contracts) | raw EOA key with full balance |

- Rotate keys on any suspicion of exposure — rotation is cheap, theft is not.
- Use HD derivation: one seed, many scoped child keys. Compromise of one child
  doesn't expose siblings if paths are separated.

## Automated signing rules

1. **Budget cap per key** — a signing key should never control more than its
   operating float.
2. **Contract allowlist** — the signer may only interact with your payment
   contracts/facilitators, not arbitrary addresses.
3. **Rate limit** — max N settlements/hour; anomaly → halt + alert.
4. **Audit log** — every signature request logged: payload hash, amount,
   destination, decision. Log the hash, not the signature material.

## Verifying payments

- Never trust a customer-supplied tx hash alone. Verify on-chain:
  confirmations ≥ required depth, correct `to`, correct token contract,
  correct amount, correct chain.
- Watch for **fake token contracts** — same symbol, different address. Pin
  contract addresses, don't resolve by symbol.
- Reorgs happen: wait for finality depth appropriate to the chain (Base/
  Polygon ~ a few blocks is fine for small amounts; larger sums wait longer).

## Incident response

1. **Suspected leak**: freeze the key (move funds to a new address from a
   clean machine), revoke credentials, check chain for unauthorized txs.
2. **Unauthorized settlement**: trace via tx hash → facilitator logs → your
   charge records. Determine if it was your bug or client abuse.
3. **Post-mortem**: write it down — what leaked, blast radius, what changed.
   Update this runbook.

## Monthly checklist

- [ ] Hot wallet balance within float policy
- [ ] No keys in repos/logs (run a secret scan)
- [ ] Unused derived keys pruned
- [ ] Facilitator/contract addresses re-verified against official sources
- [ ] Balance reconciliation: on-chain holdings = ledger expectation
