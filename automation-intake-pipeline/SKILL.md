---
name: automation-intake-pipeline
description: Design and debug form → webhook → dedupe → database/CRM intake pipelines (Airtable, Google Sheets, Podio, CRMs, webhooks). Use when building lead capture, syncing form submissions to a database, fixing lost or duplicate leads, or auditing an existing intake flow.
---

# Automation intake pipeline

The pattern: `form → webhook → transform → dedupe → store → notify`. It looks
simple; production failures are almost always dedupe, retries, or schema
drift. This is the checklist that prevents lost leads.

## Pipeline stages

```
[form] --webhook--> [receiver] --> [validate] --> [dedupe] --> [store]
                                                            --> [notify/CRM]
```

### 1. Receiver (webhook endpoint)
- Accept POST, return `200` FAST — do validation async if needed. A slow
  receiver causes form-provider retries → duplicates.
- Log the raw payload BEFORE parsing — your only recovery path when the
  transform breaks.
- Respond idempotently: same `Idempotency-Key`/`X-Request-Id` → same result.

### 2. Validate
- Required fields, types, email format. Reject with `422` + reason — but
  log rejected payloads too (they're leads you're about to lose).
- Never silently coerce bad data into the CRM — `""` in an email field
  poisons every downstream report.

### 3. Dedupe (the stage that matters)
Dedupe key priority:
1. Provider submission ID (best — Airtable/Typeform give you one)
2. Hash of (email + form_id + submitted_at ± 5min)
3. Email alone for lead capture (same person re-submitting = update, not dup)

Rules:
- **Upsert, don't insert** — a re-submission should UPDATE the record
  (person filled the form twice with more info), not create a duplicate.
- Store `first_seen_at` and `last_seen_at` separately — you need both.
- Keep a `dedupe_log` — when a human asks "why didn't this lead appear",
  the log is the answer.

### 4. Store
- Airtable: use the API with `typecast: true`; watch linked-record limits.
- Sheets: append-only via API; treat row number as unstable (sorts break it).
- SQL: proper upsert `ON CONFLICT`, never read-then-write (race condition).

### 5. Notify
- Notify AFTER store succeeds — never notify-then-store (failed store +
  sent email = phantom lead).
- Notification content: the data that matters for first response
  (name, need, source, link to record) — not the raw payload dump.

## Failure modes & fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Missing leads | Webhook URL changed / receiver 500s | Provider retry log; dead-letter queue |
| Duplicate leads | No dedupe key / retries re-insert | Upsert on stable key |
| Stale data | Sync one-way, edits don't propagate | Two-way sync or single source of truth |
| Schema breakage | Form field renamed, transform expects old name | Validate against current schema; alert on unknown fields |

## Audit checklist for an existing pipeline

- [ ] Raw payloads logged somewhere durable (S3/DB, not just console)
- [ ] Dedupe key defined and tested (submit same form twice → one record)
- [ ] Retry behavior understood: provider retries N times → your endpoint
      must be idempotent for all N
- [ ] Failure alerting: pipeline silent > X hours → someone knows
- [ ] One documented runbook: "lead missing" → check webhook log → check
      dedupe log → check store
