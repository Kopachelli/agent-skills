---
name: skill-md-authoring
description: Write SKILL.md files (agent skills) that actually get triggered and followed — frontmatter description craft, trigger coverage, progressive disclosure, asset layout, testing whether an agent picks it up. Use when creating a skill for Claude/agents, packaging a playbook as a skill, or debugging why a skill never fires.
---

# SKILL.md authoring

A skill is a markdown playbook an agent loads when its description matches the
task. The skill's job: inject expertise at the moment of need without bloating
every prompt. The description field does 80% of the work — it's the trigger.

## Frontmatter — the trigger surface

```yaml
---
name: my-skill            # lowercase-hyphen, becomes the invocation name
description: >-
  One dense paragraph. Lead with WHAT it does, then WHEN to use it —
  include the literal phrases a user would say ("write a proposal",
  "audit my MCP server"). This text is matched against every user message;
  vague descriptions = skill never fires.
---
```

Rules for `description`:
- **Front-load the trigger**: "Use when asked to X, or when the user says Y."
- **Name the synonyms** users actually type, not jargon.
- **Include negative space** if confusion is likely: "Not for Y — use Z instead."
- Keep under ~1024 chars; it's injected into context every session.

## Body structure (progressive disclosure)

```
# Skill name
## When to use / decision tree     <- agent orients fast
## The method                      <- core content, imperative voice
## Templates / checklists          <- copy-paste assets
## Anti-patterns                   <- what NOT to do (high value)
## References                      <- pointers to bundled files (loaded only if needed)
```

- Imperative voice: "Do X", "Check Y" — not "One might consider X".
- Keep SKILL.md under ~500 lines; push depth into `references/*.md` files the
  agent reads only when needed.
- Concrete > abstract: real commands, real field names, real thresholds.
  A checklist beats a philosophy.

## Asset layout

```
my-skill/
  SKILL.md           # required, the entry point
  references/        # deep docs, loaded on demand
  templates/         # copy-paste files (checklists, schemas, configs)
  scripts/           # executable helpers if the skill needs them
  examples/          # input→output pairs proving the method
```

## Testing whether it fires

1. **Trigger test**: give a fresh agent the skill + a task it should match;
   does it invoke the skill unprompted?
2. **Adversarial test**: a task it should NOT match — does it stay quiet?
3. **Follow test**: does the output actually follow the skill's method, or
   does the agent pattern-match around it?
4. Iterate on `description` until trigger precision is right — that's the
   highest-leverage edit.

## Common failure modes

- Description says what the skill IS but not WHEN to use it → never fires.
- Body is a essay → agent skims and ignores → make it scannable.
- No anti-patterns → agent does the plausible-but-wrong thing.
- Secrets/examples with real credentials → scanners reject, users get burned.
