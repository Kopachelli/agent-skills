---
name: agent-job-queue
description: Design async job patterns for agent-facing APIs — submit/poll long-running tasks, job states, idempotency, timeouts, result retrieval. Use when an agent task takes minutes (research, generation, scraping), when synchronous calls time out, or when building paid async endpoints.
---

# Agent job queue

Agents hit synchronous timeouts: an LLM call is 5s, a deep-research run is
20 minutes. The fix is the oldest pattern in computing — submit a job, get an
ID, poll for the result. This is how you productize long-running agent work.

## The contract

```
POST /v1/jobs        {task params}        -> 202 {job_id, status:"queued", poll_url}
GET  /v1/jobs/{id}                          -> {status, progress?, result?, error?}
GET  /v1/jobs/{id}/result                   -> final artifact (when done)
```

Status enum: `queued → running → done | failed | cancelled`. Never invent
extra states — agents parse this literally.

## Design rules

1. **Submit is cheap, poll is free** — charge on submit (or on done, but pick
   one and document it); polling must never cost the caller anything or
   agents will hammer it into bankruptcy.
2. **Job ID is the receipt** — return it immediately; it doubles as the
   payment reference for exactly-once reconciliation.
3. **Idempotent submit** — same params + same caller within N minutes =
   same job_id, not a duplicate charge. Hash the canonical request.
4. **Progress is optional, status is required** — `progress: 0-100` helps UX;
   `status` is what agents branch on.
5. **Results expire, metadata doesn't** — keep result artifacts ~7-30 days;
   keep job records forever for billing/audit.
6. **Timeouts are a state, not a crash** — job exceeding max_duration →
   `failed` with reason `timeout`, partial results if available.

## Failure handling

| Failure | Response |
|---|---|
| Worker dies mid-job | Reaper marks `failed` after heartbeat timeout; never leave `running` forever |
| Partial result | Store what completed; status `done` with `partial:true` + gaps listed |
| Payment settled, job fails | Refund or credit — same rule as sync endpoints |
| Duplicate submit | Return existing job_id (idempotency key) |

## Polling etiquette (document for callers)

- Backoff: 5s → 15s → 60s cap. Agents that poll every 1s get rate-limited.
- `Retry-After` header on 429/202-with-hint.
- Provide `?wait=30` long-poll option — one request blocks until done or
  timeout; better than 30 round-trips.

## Scaling notes

- Queue backend: any durable queue (Cloudflare Queues, SQS, Postgres
  `SELECT FOR UPDATE SKIP LOCKED`). The contract above is backend-agnostic.
- One job = one worker invocation; keep workers stateless, state lives in
  the job record.
- For agent fleets: shard by job_id prefix if you outgrow one queue.

## Pricing pattern (pairs with token-economics)

Async jobs justify premium pricing: sync $0.05/call vs async deep job $5–50.
The wait IS the product — charge for depth, not latency.
