---
name: mcp-server-authoring
description: Build, structure, and publish an MCP (Model Context Protocol) server — stdio vs streamable-HTTP transport, tool naming and schema design, progressive disclosure, packaging for npm/Glama/mcprush. Use when creating an MCP server, converting an API into MCP tools, or preparing a server for marketplace listing.
---

# MCP server authoring

MCP servers expose tools/resources/prompts to agent clients. This is the
practical guide to building one that works and gets listed.

## Transport choice

| Transport | When | Constraints |
|---|---|---|
| **stdio** | Local tools, `npx` install, no server to run | User must install; no remote auth story; simplest |
| **streamable HTTP** | Hosted service, multi-user, OAuth | Needs endpoint + auth; works with ChatGPT/Claude connectors |

Start stdio unless you have a reason for remote. Remote adds auth, scaling,
and payment complexity — earn it.

## Project anatomy (minimal)

```
my-mcp/
  package.json      # "bin": {"my-mcp": "index.mjs"}, files:["index.mjs"], engines node>=18
  index.mjs         # server entry — transport + tool registration
  README.md         # install line, config snippet, tool list, license
  LICENSE           # REQUIRED for Glama and most directories
  glama.json        # optional: {"$schema":".../server.json","maintainers":["you"]}
```

## Tool design rules

- **One tool per capability**, named `service_action` (`fx_get_rates`,
  not `getData`). Names are the API — agents match on them.
- **Zod/JSON-schema every input.** Vague schemas produce vague calls.
- **Descriptions carry the trigger**: write them for the agent deciding
  whether to call — include when-to-use and when-NOT-to-use.
- **Return compact structured data**, not prose. Agents parse JSON.
- **Errors are data**: return `{error, hint}` objects, not stack traces.
- **Free metadata tools**: always include a catalog/list tool so agents can
  discover what exists before paying/calling.

## Minimal stdio server (Node, no SDK needed for trivial cases)

```js
// index.mjs — speaks newline-delimited JSON-RPC over stdio
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { ListToolsRequestSchema, CallToolRequestSchema } from "@modelcontextprotocol/sdk/types.js";

const server = new Server({ name: "my-mcp", version: "0.1.0" }, { capabilities: { tools: {} } });
server.setRequestHandler(ListToolsRequestSchema, async () => ({ tools: [/* ... */] }));
server.setRequestHandler(CallToolRequestSchema, async (req) => ({ content: [{ type: "text", text: JSON.stringify(result) }] }));
await server.connect(new StdioServerTransport());
```

Prefer the official SDK (`@modelcontextprotocol/sdk`) — hand-rolling JSON-RPC
works until it doesn't (notifications, progress, cancellation).

## Packaging for distribution

- npm: `files` field, `bin` entry, semver, license. Test `npx your-pkg` cold.
- Glama: submit GitHub repo → they build via Dockerfile (`npm ci --omit=dev`
  then your start command, e.g. `mcp-proxy -- node index.mjs`). Keep
  `package-lock.json` in sync — stale locks fail their build.
- README must contain: one-line description, install config JSON snippet,
  tool list, license, repo link. Directories scrape these fields.

## Listing checklist

- [ ] LICENSE file (non-negotiable for Glama)
- [ ] Works with zero config (or documents required env vars clearly)
- [ ] `tools/list` responds fast and returns valid schemas
- [ ] README has copy-paste client config (Claude Desktop, Cursor, etc.)
- [ ] glama.json with maintainer
- [ ] Semantic version + GitHub release for auto-release pipelines
