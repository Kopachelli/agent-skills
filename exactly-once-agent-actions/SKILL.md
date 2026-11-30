---
name: exactly-once-agent-actions
description: Design retry-safe agent actions with exactly-once semantics — idempotency keys, outcome ledgers, unknown-state reconciliation, and lease fencing. Use when an agent performs payments, API writes, emails, or any side effect that must not double-execute.
---

# Exactly-Once Agent Actions

Topics: idempotency, exactly-once, agent-reliability, payments, retries, reconciliation, ledger.

The core problem: a timeout tells you what *your caller* observed, not what the *provider* did. An agent that retries a "charge card" or "send email" call after a timeout can double-charge or double-send. This skill gives you the patterns to make external side effects safe under retries, crashes, and concurrent workers.

## The mental model

Separate three things most code conflates:

1. **Intent** — "I want operation X to happen." Persist it *before* calling the provider, with a durable `operationId` you generate once and reuse on every retry.
2. **Outcome** — what the provider actually did. Record it once, replay it forever. Never re-execute a recorded terminal outcome.
3. **Uncertainty** — the response was lost. Report `unknown`, never guess. Resolve via provider lookup (`reconcile`) or explicit operator policy.

## Implementation: effect-ledger pattern

Reference implementation: `effect-ledger` (npm, zero deps beyond Node ≥ 22.13).

```ts
import { createLedger, MemoryStore } from 'effect-ledger';

const ledger = createLedger({ store: new MemoryStore() });

const outcome = await ledger.execute({
  scope: tenantId,                  // multi-tenant isolation boundary
  operationId: savedOperationId,    // YOUR durable intent ID — stable across retries
  input: invoiceInput,              // fingerprinted automatically
  adapter: invoiceProvider,         // { run(ctx, input), lookup?(ctx, input) }
});

if (outcome.status === 'unknown') {
  const checked = await ledger.reconcile({
    scope: tenantId,
    operationId: savedOperationId,
    adapter: invoiceProvider,
  });
  // Application policy decides what happens next — NOT automatic retry.
}
```

### Adapter contract

```ts
interface ActionAdapter {
  run(ctx: RunContext, input): Promise<TResult>;
  lookup?(ctx: RunContext, input): Promise<LookupResult>;
}
```

- Throw an error marked `definitive: true` (or `name === 'DefinitiveError'`) when you can *prove* the effect did not happen → record becomes `failed`, safe to retry with a new intent.
- Any other throw → record becomes `unknown`. The effect may have happened.
- `lookup` reports `{ status: 'succeeded' | 'failed' | 'pending' | 'unknown' }` — implement it whenever the provider exposes any status endpoint (payment status, order lookup, message delivery receipt).
- Pass `ctx.idempotencyKey` (stable per operation) to `adapter.run` when the provider supports idempotency keys — belt and suspenders.

### Store options

- `MemoryStore` — tests, single-process apps.
- `SqliteStore` — durable via `node:sqlite` (Node ≥ 22.13; pin your version, it's experimental on 22).
- `D1Store` — Cloudflare D1 at the edge; apply `D1_SCHEMA_SQL` once.
- Custom `LedgerStore` — contract is three methods: `get`, `insert`, `updateIf` (must be atomic conditional write).

## Decision table — what the ledger guarantees

| Situation | Correct behavior |
|---|---|
| Completed op submitted again | Replay recorded outcome; adapter NOT called |
| Concurrent workers, same operation | Exactly one runs; others get `in-progress` or replayed outcome |
| Same `operationId`, different input | `FingerprintMismatchError` — mint a NEW operationId for a new intent |
| Response lost after provider committed | Status `unknown` — never silently retried |
| Provider has no lookup | Record stays `unknown`; policy decides (alert a human, wait, reconcile later) |

## Supporting patterns

**In-flight dedupe (no durability needed):** `one-flight` collapses concurrent identical async calls into one execution — use for cache-fill and read paths, NOT for side effects.

**Deadline propagation:** `time-budget` propagates a deadline through nested calls so a retry storm can't outlive its parent request.

**Audit trail:** pair with `verifiable-log` (hash-chained log) so every ledger transition is tamper-evident — required for financial reconciliation.

## Hard rules

- `leaseMs` must exceed worst-case `adapter.run` duration. A run that outlives its lease can be duplicated — same limit every lease system has. Set it generously.
- `restart: true` is explicit opt-in for `failed`/`unknown` records. NEVER auto-restart `unknown` — the external effect may already have happened.
- All state transitions are fenced by `attemptId` — a stale worker cannot overwrite a newer attempt. Don't bypass this with direct store writes.
- The ledger cannot prove what a provider did. Without `adapter.lookup`, `unknown` stays unknown until resolved.

## When this is overkill

- Read-only operations and idempotent PUTs that the provider itself dedupes → just retry.
- Single-process scripts with no concurrency → `one-flight` + a retry loop suffices.
- Provider offers true idempotency keys AND you trust its dedupe window → ledger still recommended for audit, but the key does the heavy lifting.

## Anti-patterns

- Retrying on timeout without recording intent — the classic double-charge bug.
- Generating a new `operationId` per retry attempt — defeats the entire mechanism.
- Treating `unknown` as `failed` and auto-retrying — you will eventually double-execute.
- Putting the ledger write *after* the provider call — intent must be durable BEFORE the side effect.
