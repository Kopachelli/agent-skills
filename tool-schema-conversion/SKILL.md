---
name: tool-schema-conversion
description: Verify AI tool-schema conversions don't silently drop constraints — shared conformance corpus, drift diagnostics with JSON paths, and counterexample generation. Use when building MCP servers, SDK gateways, or provider pipelines that transform JSON Schema between layers.
---

# Tool Schema Conversion

Topics: mcp, json-schema, tool-calling, sdk, gateway, conformance, validation.

The silent failure this prevents: your app defines a tool with `maxItems: 5`, the schema passes through a library, an SDK, a gateway, and a model provider — and arrives as bare `type: array`. The model now generates 500-element arrays and your downstream code falls over. Constraint drift between schema layers is invisible until production. This skill is the conformance-checking discipline.

## The core question

> *"Does this tool definition still mean the same thing after passing through a schema library, SDK, gateway, and model provider?"*

Reference implementation: `schema-conformance` (npm, zero deps, Node + browsers).

```ts
import { checkConversion, findCounterexample, profileConverter, runCorpus } from 'schema-conformance';

// Audit one conversion.
const diagnostics = checkConversion(originalSchema, convertedSchema);
// → [{ code: 'constraint-dropped', path: '$.properties.tags.maxItems', ... }]

// Prove acceptance drift with a concrete value.
const ce = findCounterexample(originalSchema, convertedSchema);

// Profile YOUR converter against the shared corpus in CI.
const results = profileConverter((schema) => myConverter(schema));
// results[i].passed === false → a supported constraint was lost
```

## Diagnostic codes

| Code | Meaning |
|---|---|
| `constraint-dropped` | A constraint keyword vanished (`maxItems`, `pattern`, `minimum`, `enum`, `additionalProperties: false`, …) |
| `constraint-changed` | A constraint's value differs (`enum` narrowed, `type` widened, `required` altered) |
| `property-dropped` | A `properties` entry disappeared |
| `structure-changed` | A schema node became a non-object |

Supported keywords: `type`, `enum`, `const`, `required`, `properties`, `additionalProperties`, `items` (schema and tuple forms), `minItems`/`maxItems`, `uniqueItems`, `minLength`/`maxLength`, `pattern`, `minimum`/`maximum`, `exclusiveMinimum`/`exclusiveMaximum` (both draft forms), `multipleOf`, `minProperties`/`maxProperties`.

Annotation keywords (`title`, `description`, `format`, `$schema`) are ignored — they don't affect acceptance.

## Using the evidence, not just the diff

`findCounterexample` uses bounded probe generation to produce a **concrete value the original accepted but the conversion rejects** — that's the bug report your SDK maintainer can act on, not "something might be different." `null` means "no counterexample found in bounded sampling", NOT "schemas are equivalent" — say that in your report.

`validate(value, schema)` implements the matching validation subset for building your own probes.

## Where this fits in an MCP/tool pipeline

```
App contract schema
  → schema library transform        ← checkConversion here
  → SDK serialization               ← and here
  → gateway/provider normalization  ← and here (the usual culprit)
  → model provider tool definition  ← final check before deploy
```

Run `profileConverter` in CI for every transform stage you own. Gate releases on `passed === true` for the supported keyword subset.

## Directionality — read carefully

The checker is **directional**: it detects losses *relative to the original*. Constraints a converter *adds* are not reported as diagnostics — they surface through `findCounterexample` (the converted schema may now reject values the original accepted). Both directions matter; run the check both ways when in doubt.

## Honest limits

- Covers the keyword subset above — **not full JSON Schema**. `oneOf`/`anyOf`/`$ref`/`if-then` are outside the corpus; unknown keywords are ignored on both sides.
- Intended as a **development dependency**: run it in converter/SDK test suites, not on production request paths.
- `findCounterexample` is bounded sampling — absence of a counterexample is weak evidence, presence is proof.

## Anti-patterns

- Assuming "the SDK docs say it supports JSON Schema" means all keywords survive — verify with the corpus.
- Testing only happy-path round-trips — the drift shows up on constraint keywords, which happy paths never exercise.
- Fixing drift by stripping constraints from your contract "to match what survives" — that surrenders validation at the source. Fix the converter or add a compensating validator at the boundary.
- Shipping schema transforms without CI coverage — drift is introduced by upstream library updates, not just your code.
