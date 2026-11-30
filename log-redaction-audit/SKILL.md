---
name: log-redaction-audit
description: Audit codebases and log pipelines for secret leakage — recursive redaction of keys, tokens, and credentials at any depth, plus free-text scrubbing of PEM blocks, JWTs, and API key formats. Use before shipping agent logging, reviewing PRs that touch logging, or preparing a compliance evidence pass.
---

# Log Redaction Audit

Topics: security, secrets, redaction, logging, compliance, pii, audit.

Secrets leak into logs constantly: a thrown error carrying request headers, a debug print of a config object, a stack trace with an env var inlined. This skill is the audit checklist + implementation for catching them before they reach your log store.

## The two-layer model (redact-log pattern)

Reference implementation: `redact-log` (npm, zero deps).

**Layer 1 — key-based.** Tokenizes object keys into words (`userPassword` → `[user, password]`) and matches against a curated sensitive-term list. Deliberately does NOT substring-match: `bypass`, `compass`, `tokenizer` stay intact. This is what catches `auth.sessionKey`, `config.api_key`, `headers.Authorization` at any nesting depth.

**Layer 2 — pattern-based.** High-precision secret shapes in free text: PEM blocks, JWTs, `Bearer`/`Basic` credentials, OpenAI/Anthropic/GitHub/Slack/Stripe/AWS key formats, URL-embedded `user:pass@host`.

```ts
import { redact, redactError, scrubString, redactJson } from 'redact-log';

// Structured values: sensitive keys masked at any depth
const safe = redact({
  user: 'alice',                                    // untouched
  auth: { password: 'hunter2', sessionKey: 'abc' }, // → '[REDACTED]'
  request: { headers: { Authorization: 'Bearer eyJ…' } },
});

// Errors: message + stack + own props scrubbed
console.log(redactError(err));

// Free text: known secret shapes masked in place
scrubString('failed: Bearer abc123… ghp_…');

// JSON payloads end-to-end
redactJson(JSON.stringify(payload));
```

## Audit checklist — run against any codebase or PR

1. **Find every logging call near secrets.** Grep for `console.log`, `logger.*`, `log.` within N lines of: auth headers, token variables, `process.env`, config objects, request/response bodies.
2. **Check error paths hardest.** `redactError` exists because error messages and stacks are the #1 leak vector — providers echo request data in error bodies.
3. **Verify redaction is applied at the boundary, not per-call-site.** A transport/wrapper-level `redact()` beats 40 hand-rolled `if (key === 'password')` checks that the next dev won't replicate.
4. **Test with realistic shapes.** Feed it a JWT, a PEM block, a `Bearer` header, an `sk-` OpenAI key, a Stripe `sk_live_`, a GitHub `ghp_`. Each should come out `[REDACTED]`.
5. **Check what is deliberately NOT redacted.** Bare 64-hex strings pass through (they're usually tx hashes/digests your logs need). If your system uses hex-encoded secrets, add `extraKeys`/`extraKeyPatterns`.

## Configuration hooks

```ts
redact(value, {
  extraKeys: ['internalApiToken'],        // your domain-specific names
  extraKeyPatterns: [/^x-custom-/i],      // families of sensitive headers
  allowlist: ['requestId'],               // keys that LOOK sensitive but aren't
  mask: (key, value) => '***',            // custom masking
  maxDepth: 32, maxNodes: 100_000,        // guards against pathological input
  scrubStrings: true,                     // also pattern-scrub string values
});
```

Guards matter: `maxDepth`/`maxNodes` truncate pathological inputs instead of hanging. Input is never mutated; class instances degrade to safe representations (`[BYTES n]`, `[FUNCTION name]`).

## Honest limits — state these in your audit report

- Redaction is **best-effort pattern matching, not proof**. A secret in an unrecognized format passes through. That's why `extraKeys` and `scrubString` hooks exist — extend them when you find a new shape.
- It's for *your* logs. Don't send redacted output anywhere you wouldn't send the raw secret — redaction reduces blast radius, it doesn't make data safe to ship to a third party.
- Key matching is term-list based; exotic names like `cred2` won't match unless added via `extraKeyPatterns`.

## Quick audit grep patterns

```bash
# Log calls near env/secret access
grep -rn "console\.\|logger\.\|log\." --include="*.ts" src/ | grep -i "env\|secret\|token\|key\|auth\|pass"

# Errors logged raw (should be redactError)
grep -rn "catch.*{" src/ | grep -i "log\|console"

# request/response body logging
grep -rn "body\|headers\|payload" src/ | grep -i "log\|console"
```

## Anti-patterns

- Logging the error object raw: `logger.error(err)` — use `redactError(err)`.
- Redacting only at the sink but not in error messages constructed upstream.
- Writing your own regex list for 3 key names — use the curated term list + `extraKeys`.
- Assuming `password` is the only sensitive key — tokens, session keys, auth headers, connection strings all leak.
