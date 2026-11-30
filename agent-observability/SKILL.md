---
name: agent-observability
description: Design trace and audit logging for agent runs — what to record (tool calls, costs, decisions, errors), schema design, tamper-evidence, cost attribution. Use when building agent infrastructure, debugging agent behavior, proving what an agent did, or adding observability to an MCP/tool pipeline.
---

# Agent observability

Agents fail in ways logs alone don't explain: wrong tool choice, silent
retries, cost blowouts, prompt drift. This is the minimal observability
model that makes runs debuggable and auditable.

## What to record per run

```
run {
  run_id, agent_id, task_summary, started_at, ended_at, status
  model, prompt_version, skill_versions[]
  steps[]: {
    step_id, type (llm|tool|decision|error),
    name, input_hash, output_hash,      // hashes, not payloads — PII-safe
    tokens_in, tokens_out, cost_usd,
    latency_ms, parent_step_id
  }
  totals: steps, tokens, cost_usd, wall_time
}
```

## Design rules

1. **Hash payloads, don't store them** — `input_hash`/`output_hash` give you
   correlation and tamper-evidence without warehousing user data. Store full
   payloads only when debugging requires it, with a TTL.
2. **Cost per step, not per run** — the expensive step is always the one you
   didn't instrument. Attribute tokens/cost at the step that incurred them.
3. **Parent-child step IDs** — agents nest (plan → tool → sub-agent). A flat
   log can't reconstruct the tree; parent_step_id can.
4. **Record decisions, not just actions** — "chose tool X over Y because…"
   is the difference between a trace and a mystery.
5. **Immutable append** — observability records are write-once. Corrections
   are new records, never edits. (Hash-chain if you need tamper-evidence.)

## Minimum viable implementation

- One table/collection: `agent_runs` + `agent_steps` (or a single JSONL file
  per run for small scale).
- Emit a `run_completed` summary event — dashboards and alerts key off it.
- Sample full payloads at ~1% for debugging; always keep hashes.

## Alerting thresholds

- Cost/run > 3× rolling median → flag
- Step retry count > 2 → flag (agents retry-loop silently)
- Tool error rate by tool name → surface which tool is flaky
- Run duration > p95 → flag

## Debugging workflow

1. Find run by task/time → load step tree
2. First anomaly: highest-cost step, first error step, or decision that
   contradicts the skill's method
3. Compare input_hash/output_hash against a known-good run to isolate drift
4. If prompt/skill changed recently, diff versions — most "agent got dumber"
   bugs are a silent skill edit

## Audit use-case (the money one)

For paid agent services, the trace IS the invoice defense: "show me what the
agent did with my $5" → step tree with costs. Design it to be exportable to
the customer, not just internal.
