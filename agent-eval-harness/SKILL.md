---
name: agent-eval-harness
description: Build a lightweight evaluation harness for agent skills and prompts — trigger tests, output rubrics, regression sets, scoring. Use when testing whether an agent follows a skill, comparing two prompt versions, or certifying a skill before marketplace listing.
---

# Agent eval harness

"Does the agent actually follow the skill?" is testable. This is the minimal
harness — no framework needed, works with any agent you can prompt.

## The three test layers

### 1. Trigger tests (does it fire?)

Give the agent the skill installed + a task. Record: invoked or not.

```
Task: "check if this API key leaked in my repo"
Expected: secret-scanning skill fires
Failure: agent answers from general knowledge instead
```

Run 5-10 trigger cases per skill: 3 should-match, 2 edge-match, 3 should-NOT-match.
Score = correct fire/no-fire rate. Below 80% → fix the description.

### 2. Output rubric (does it follow?)

For each should-match task, score the output 0-2 on each criterion:

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Follows skill method | ignored it | partially | fully |
| Uses skill's templates/checklists | none | adapted | exact |
| Catches skill's anti-patterns | commits them | avoids some | avoids all |
| Output format | wrong | partial | as specified |

Total /8 per task. Aggregate across tasks → skill score.

### 3. Regression set (does it stay fixed?)

Keep every task that ever caught a failure. Re-run the full set after ANY
skill edit. A change that fixes trigger precision but breaks method-following
is a regression — the harness exists to catch exactly that.

## Minimal harness implementation

```python
# evals.py — pseudo-code, adapt to your agent runner
CASES = [
  {"task": "...", "should_trigger": True, "rubric": {...}},
  {"task": "...", "should_trigger": False},
]
for case in CASES:
    out = run_agent(case["task"], skills=[SKILL])
    fired = skill_name in out.invoked_skills
    assert fired == case["should_trigger"]
    if case["should_trigger"]:
        score = rubric_score(out.text, case["rubric"])
```

Store cases as markdown/JSON files — they ARE the product's test suite.

## Scoring discipline

- **One rater, blind to version** when comparing skill A/B — anchoring ruins
  comparisons.
- Run each case 3× — agent outputs are stochastic; a skill that passes 1/3
  is broken.
- Track per-criterion scores, not just totals — "format 2/2, method 0/2"
  tells you exactly what to fix.

## Marketplace angle

Agensi/mcprush reviewers run their own evals; a skill with a published
"tested against N cases, M% pass" note in the listing converts better and
survives review questions. Include your eval summary in the listing copy.

## Anti-patterns

- Testing only happy-path tasks (real users are adversarial and vague)
- Rubrics that measure style instead of method-following
- Never re-running the regression set after edits
- Eval prompts written by the skill author only — get one outsider's cases
