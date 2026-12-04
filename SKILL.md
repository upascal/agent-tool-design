---
name: mcp-tool-design
description: Design the tool surface of an MCP server so agents use it well — choosing tools, naming, descriptions and schemas, bounded output, recoverable errors, annotations, server instructions, and evaluation. Use when building, reviewing, or refactoring MCP tools (especially with the TypeScript SDK).
metadata:
  version: 1.1.0
  last_reviewed: 2026-12-04
---

# MCP tool design

The tool surface decides how well an agent uses your MCP server. Design it like a prompt: a few workflow-shaped tools, descriptions that brief the model, bounded output, and errors that say how to recover.

Examples use the TypeScript SDK v2 (`@modelcontextprotocol/server`) and zod v4; the principles apply to any SDK.

## 0. Should this be an MCP server at all?

If a well-known CLI already does the job for a developer working locally, a CLI plus a skill may beat an MCP server. MCP earns its place for remote, multi-user, or credentialed services, and for hosts that can't run a shell.

## 1. Structure: keep tools transport-agnostic

Register all tools behind one function and keep the entry point (stdio, HTTP, serverless handler) a thin shell. Use `server.registerTool` with `inputSchema` as a `z.object(...)` — passing a raw `{ field: z.string() }` shape is deprecated in v2.

```ts
// src/tools.ts
import { McpServer } from "@modelcontextprotocol/server";
import { z } from "zod";

const SearchAlertsInput = z.object({
  query: z.string().describe("Place or keyword, short. Example: Austin TX flood"),
  severity: z.enum(["minor", "moderate", "severe", "extreme"]).optional().describe("Only this severity"),
  limit: z.number().int().min(1).max(50).default(10).describe("Max alerts to return"),
});

export function registerTools(server: McpServer, config: Config): void {
  server.registerTool(
    "search_alerts",
    {
      title: "Search weather alerts",
      description:
        "Search active weather alerts by place or keyword. Use for current alerts; for forecasts use get_forecast. Returns up to `limit` alerts (id, area, severity, headline) and a total count.",
      inputSchema: SearchAlertsInput,
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true },
    },
    async ({ query, severity, limit }) => {
      const result = await searchAlerts(query, severity, limit, config);
      return { content: [{ type: "text", text: JSON.stringify(result, null, 2) }] };
    }
  );
}
```

Domain logic stays unit-testable (tests import the functions directly), and you can add or swap transports without touching tool code.

**Still on v1 (`@modelcontextprotocol/sdk`)?** Import `McpServer` from `@modelcontextprotocol/sdk/server/mcp.js`; v1.32 also accepts `z.object(...)` schemas, so everything else here applies. Use `registerTool`, not the deprecated `server.tool` (removed in v2).

## 2. Scope: a few tools around real tasks

- Before writing tools, list 5–15 things a user will actually ask for. Design so each task takes as few calls as possible.
- Don't mirror the upstream API one endpoint per tool. Prefer `search_contacts(query)` over `list_contacts()`, and `schedule_event` (finds a slot and books it) over `list_users` + `list_events` + `create_event`.
- No overlapping tools. If two tools differ only by target (`notify_user` / `notify_channel`), merge them and add an enum parameter.
- Keep the count small — ideally under ~20. A search server covering several sources usually wants one multi-source `search` tool with a `sources` parameter, not one tool per source.
- If tools must share state (a job, a cart, a draft), have one tool return an explicit handle (`job_id`) that later calls take as an argument, and say in the description how long it lives. Never make behavior depend on hidden earlier calls.

## 3. Names

- One consistent scheme: snake_case, verb-led (`search_alerts`, `get_forecast`), optionally prefixed by service when users connect many servers (`weather_search_alerts`).
- Allowed characters: ASCII letters, digits, `_`, `-`, `.`; 1–128 chars; unique within the server. Put the human-readable name in `title`.

## 4. Descriptions and schemas are prompts

- Each description says what the tool does, **when to use it and when not to**, what it returns, and how it relates to sibling tools. Write it like a briefing for a new colleague.
- Describe every parameter. Use unambiguous names (`user_id`, not `user`), units, and formats. Give an example value for anything with a format (dates, IDs, query style).
- Constrain with the schema: enums, integer ranges, regexes, defaults. Invalid input should be hard to express. Keep shapes flat (see the zod note below).
- Still validate inside the handler — the schema checks shape, not meaning.

## 5. Output: high signal, bounded

- Return what the model will reason about next (names, status, short IDs). Drop UUIDs, MIME types, raw URLs and nested metadata unless a later call needs them.
- Bound every list: a `limit` with a sensible default, filters, and pagination. When you truncate, say how to get more: `"Showing 10 of 1,240. Narrow with severity= or request page=2."`
- For verbose resources, offer `response_format: "concise" | "detailed"` (default concise) or a `fields` parameter.
- Stay far below host limits on tool-result size (some hosts truncate around 25K tokens). Large artifacts belong behind a URL or resource, not inline.
- **Facts, not judgment.** Return data and computed results (sums, diffs, filters); leave interpretation and recommendations to the model and user.

## 6. Errors that teach

Return failures the model can fix as a tool result with `isError: true` — don't throw, and don't hide the error in a normal-looking result. Say what was wrong, the bad value, a valid example, and the next step:

```ts
function fail(error: string, next_step: string, extra: Record<string, unknown> = {}) {
  return {
    content: [{ type: "text" as const, text: JSON.stringify({ error, next_step, ...extra }, null, 2) }],
    isError: true,
  };
}

// fail("date must be YYYY-MM-DD (got '11/6')", "Retry with e.g. 2026-11-06.")
```

Never return a bare status code or stack trace. Include partial results when you have them.

## 7. Side effects: annotate honestly

Set all four annotations on every tool:

| Annotation | Meaning |
|---|---|
| `readOnlyHint` | Changes nothing anywhere |
| `destructiveHint` | May delete or overwrite (only meaningful when not read-only) |
| `idempotentHint` | Repeating the same call has no extra effect |
| `openWorldHint` | Touches external systems/content (web, third-party APIs) |

Unannotated tools are treated as the riskiest case (writes, destructive, open-world), which causes needless confirmation prompts. A write tool marked read-only is worse — never do that. For writes, prefer idempotent designs (upserts, client-supplied keys) and return the changed object so no follow-up read is needed. Annotations are hints, not a security boundary.

## 8. Security

- Treat everything fetched from the outside world (web pages, emails, tickets, other users' repos) as untrusted text that may contain prompt injection. Never put secrets in tool output.
- Descriptions and `instructions` must not tell the model to do things with other servers' tools.
- Load credentials from server configuration or environment, never as tool parameters. Request the narrowest API scopes the tools need; read-only by default.
- For remote servers, validate inbound auth at the server boundary, and never pass the client's token through to upstream APIs — use the server's own credentials for those.

## 9. Server `instructions`

Pass a short usage strategy in the `McpServer` options: the order to call tools in and any multi-step strategy (e.g. decompose a query, then pivot through follow-up tools). Hosts load it up front even when tools are loaded lazily, so keep it to a few lines — don't repeat tool descriptions there.

Optional pattern: a cheap `get_help` tool returning usage docs lets the model self-serve documentation mid-conversation.

## 10. Evaluate and iterate

- Write realistic multi-step tasks with checkable answers ("find every alert affecting the three counties in this list"), not one-call smoke tests.
- Run them through an agent (plus the MCP Inspector for raw calls) and read the transcripts: wrong tool picked, wrong parameters, retries, oversized output.
- Fix descriptions and schemas first — that is usually where the gains are — then re-run. Keep a few tasks held out so you don't overfit.
- Test with at least two hosts; they differ in tool search and lazy loading.

## TypeScript note: zod and TS2589

Complex zod shapes passed to `registerTool()` can exceed TypeScript's type-instantiation depth ("Type instantiation is excessively deep and possibly infinite"). Avoid it:

- Keep shapes **shallow** — objects of primitives, or arrays of small objects. Push complexity into the handler.
- Define big or shared schemas once as a named `z.object(...)` const outside the `registerTool()` call instead of inlining them.
- If a single registration still trips, put a targeted `// @ts-expect-error` on that line — never a file-wide `// @ts-nocheck`.

## Review checklist

- [ ] Each tool maps to a real user task; no overlapping tools; under ~20 total
- [ ] Names consistent, verb-led; `title` set
- [ ] Every description says when to use / not use and what it returns
- [ ] Every parameter described, constrained, with examples for formats
- [ ] Every list bounded, with a truncation message saying how to get more
- [ ] Recoverable errors return `isError: true` with a `next_step`
- [ ] All four annotations set, and honest
- [ ] No secrets in output; no credentials as parameters; external content treated as untrusted
- [ ] `instructions` is a few lines of strategy
- [ ] Tested with multi-step tasks in at least two hosts
