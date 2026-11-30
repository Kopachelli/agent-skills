---
name: marketplace-launch-kit
description: Launch a digital product (skill, MCP server, prompt pack) on agent marketplaces — platform comparison, listing copy templates, pricing strategy, review preparation, cross-listing workflow. Use when publishing a skill/server to Glama, mcprush, Agensi, MCPMarket, Swarms, or similar directories.
---

# Marketplace launch kit

Getting a digital product listed across agent marketplaces is a repeatable
process. This is the playbook — platform facts, copy templates, and the
order of operations that avoids rework.

## Platform quick-reference

| Platform | Sells | Fee | Payout | Listing requirement |
|---|---|---|---|---|
| **Glama** | MCP servers (directory) | free | n/a | GitHub repo + LICENSE + passing build |
| **mcprush** | MCP servers + skills | 12% | Stripe weekly | Publisher account (different email than customer acct) |
| **Agensi** | SKILL.md skills | 30% | Stripe or USDC-Solana | ZIP upload + security scan + review |
| **MCPMarket** | SKILL.md skills | TBD | TBD | GitHub/Google OAuth + Pro account |
| **Swarms** | skills/prompts/agents | 10% | card/crypto/Solana | /launch flow |
| **skillhq.dev** | skills + GPT configs | 15% | Stripe | `skillhq publish` CLI |
| **smithery** | MCP registry | free | none | visibility only, no sales |

## Order of operations

1. **Package once**: build the canonical artifact (SKILL.md folder or repo)
   before touching any marketplace. Every platform consumes the same core.
2. **Glama/repo first**: if it's an MCP server, get the GitHub repo clean
   (LICENSE, README, lockfile in sync) — directories scrape it.
3. **Write listing copy once, adapt per platform** — title, description,
   tags are 80% shared; price/category differ.
4. **Submit to review-heavy platforms last** — Agensi/mcprush review takes
   24-48h; submit early, fix issues while waiting.
5. **Track every listing URL** in one sheet — you will need them for
   cross-promotion (README badges, PRs to awesome-lists).

## Listing copy template

```
Title: [Product] — [one-line outcome]

Short description (1-2 sentences, keyword-rich):
[What it does] + [who it's for] + [key differentiator]

Long description:
- Problem it solves (1-2 lines)
- What you get (files/tools/endpoints)
- How it works (3 bullets max)
- Requirements (runtime, deps, config)
- Example use case (concrete, not abstract)

Tags: [8-12: domain, format, use-case, audience]
Price: [see pricing section]
```

## Pricing strategy

- **Anchor to value, not cost**: a skill saving 2h/month justifies $15-30;
  price against the alternative (contractor time, other tools).
- **Launch band**: $9-19 for single skills, $25-49 for bundles/playbooks.
  Below $5 signals low quality on agent marketplaces; above $50 needs
  social proof you don't have yet.
- **Free tier strategy**: 2-3 free skills as loss-leaders → ratings →
  paid conversions. Free listings also satisfy "active seller" signals.
- **Adjust after 30 days**: if 0 sales, drop 30% or rewrite the listing
  (weak listings don't fix themselves with time).

## Review preparation

Marketplaces run automated scans + human review. Pre-check:
- [ ] LICENSE file present (Glama hard-requires)
- [ ] No secrets/keys in package (they scan)
- [ ] README has install/config instructions a stranger could follow
- [ ] Tool/skill descriptions don't contain imperative injection text
- [ ] Version number + changelog
- [ ] Works with zero config OR documents every required env var

## Cross-promotion loop

- Every approved listing → add badge/link to the product's README
- README badges → drive traffic back to marketplace listings
- Marketplace listings → submit to awesome-lists (punkpeye etc. — they
  require the Glama badge)
- Each new listing makes the next one easier (seller history, ratings)

## Common rejection reasons (and fixes)

| Reason | Fix |
|---|---|
| Missing LICENSE | Add LICENSE, resubmit |
| Can't build/start | Fix Dockerfile/lockfile, test cold install |
| Vague description | Rewrite with trigger keywords + concrete outcomes |
| Security scan flags | Remove suspicious patterns, resubmit |
| Duplicate/low-effort | Differentiate — bundles and niche depth beat clones |
