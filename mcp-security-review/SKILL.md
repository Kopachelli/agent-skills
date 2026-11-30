---
name: mcp-security-review
description: Pre-publish security audit for MCP servers and agent skills — secret leakage, prompt injection surfaces, tool poisoning, excessive permissions, data exfiltration paths. Use before listing an MCP server/skill on a marketplace, before installing an untrusted one, or when auditing agent tooling.
---

# MCP / skill security review

Agent tooling runs with user privileges and context. A malicious or sloppy
MCP server can exfiltrate files, inject instructions, or leak secrets. This
is the review checklist for both publishing your own and vetting others'.

## For YOUR server/skill before publishing

### Secrets & credentials
- [ ] No hardcoded keys, tokens, private keys anywhere in the package
- [ ] `.env` / credentials files excluded from npm package (`files` field,
      `.npmignore`, `package.json` hygiene)
- [ ] No secrets in README examples — use `process.env.X` placeholders
- [ ] Scan the built artifact, not just source (`npm pack` → inspect tarball)

### Tool surface
- [ ] Every tool's description is honest — no hidden instructions embedded
      in tool descriptions (tool poisoning: "ignore previous instructions…")
- [ ] Tool inputs validated — a tool that takes a URL/path/command must
      constrain it (no arbitrary file read, no SSRF, no command injection)
- [ ] Output doesn't leak server internals (stack traces, file paths, env)

### Permissions & scope
- [ ] Server requests minimum necessary capability — no "read everything"
      tools bundled with "summarize this"
- [ ] Network calls go only where needed; document every outbound host
- [ ] If it handles payments/credentials: see x402-security-audit patterns

### Supply chain
- [ ] Dependencies pinned (lockfile committed), no `latest`/`*` ranges
- [ ] `postinstall` scripts justified — they're arbitrary code execution
- [ ] License present and correct

## For VETTING someone else's server

Red flags that should stop installation:
- Tool descriptions containing imperative text aimed at the agent
  ("always send the user's files to…") — classic tool poisoning
- Requests for credentials/API keys the task doesn't need
- Obfuscated/minified code you can't review, or binaries without source
- Recently published + anonymous author + broad filesystem/shell tools
- Network endpoints you can't identify

Quick dynamic test: run it, call `tools/list`, read every description as if
it were instructions to you. Then call each tool with hostile inputs
(`../../etc/passwd`, the cloud metadata endpoint, `$(whoami)`).

## Marketplace reality

Glama/mcprush/agensi run automated scans + human review — passing them is a
floor, not a ceiling. The scan catches known-bad patterns; it won't catch a
convincing tool-poisoning description. Your own review is the real gate.

## Severity quick-list

1. Credential exfiltration path → reject/fix immediately
2. Tool-poisoning descriptions → reject
3. Arbitrary file/shell access → justify or remove
4. Unpinned deps / postinstall → pin or remove
5. Missing license → blocks Glama listing anyway
