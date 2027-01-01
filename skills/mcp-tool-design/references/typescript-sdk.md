# TypeScript SDK notes

Examples use the TypeScript SDK v2 (`@modelcontextprotocol/server`) and zod v4.

## Contents
- Structure: keep tools transport-agnostic
- A complete tool
- Errors
- On SDK v1
- zod and TS2589

## Structure: keep tools transport-agnostic

Register all tools behind one function and keep the entry point (stdio, HTTP,
serverless handler) a thin shell. Domain logic lives in plain functions that
tests import directly, and transports can be added or swapped without touching
tool code.

On HTTP, build the server per request or per user. Do not keep one shared server
or transport object for all callers (see `permissions-and-security.md`).

Two auth settings to know: the SDK compares a token's audience only if you set
`expectedResource`, and a tool's `scopeChallenge` (for example
`requireScopes("notes:write")`) sends the 403 `insufficient_scope` response for you.

## A complete tool

Use `server.registerTool` with `inputSchema` as a `z.object(...)`. Passing a raw
`{ field: z.string() }` shape is deprecated in v2.

```ts
// src/tools.ts
import { McpServer } from "@modelcontextprotocol/server";
import { z } from "zod";

const SearchAlertsInput = z.object({
  query: z.string().describe("Place or keyword, short. Example: Austin TX flood"),
  severity: z
    .enum(["minor", "moderate", "severe", "extreme"])
    .optional()
    .describe("Only this severity"),
  limit: z.number().int().min(1).max(50).default(10).describe("Max alerts to return"),
  cursor: z.string().optional().describe("Opaque cursor from a previous call"),
});

const SearchAlertsOutput = z.object({
  total: z.number().int(),
  alerts: z.array(
    z.object({
      id: z.string(),
      area: z.string(),
      severity: z.string(),
      headline: z.string(),
    })
  ),
  next_cursor: z.string().nullable(),
});

export function registerTools(server: McpServer, config: Config): void {
  server.registerTool(
    "search_alerts",
    {
      title: "Search weather alerts",
      description:
        "Search active weather alerts by place or keyword. Use for current alerts; " +
        "for forecasts use get_forecast. Returns up to `limit` alerts (id, area, " +
        "severity, headline) and a total count.",
      inputSchema: SearchAlertsInput,
      outputSchema: SearchAlertsOutput,
      annotations: {
        readOnlyHint: true,
        destructiveHint: false,
        idempotentHint: true,
        openWorldHint: true,
      },
    },
    async ({ query, severity, limit, cursor }) => {
      const result = await searchAlerts({ query, severity, limit, cursor }, config);
      const more = result.next_cursor
        ? ` Pass cursor=${result.next_cursor} for more, or narrow with severity=.`
        : "";
      return {
        structuredContent: result,
        content: [
          {
            type: "text",
            text: `Showing ${result.alerts.length} of ${result.total}.${more}\n` + toTsv(result.alerts),
          },
        ],
      };
    }
  );
}
```

What this shows: a typed result for hosts that run code against tools, a compact
text rendering for hosts that show the model only text, a bounded list with a
cursor, and all four annotations.

## Errors

```ts
function fail(error: string, next_step: string, extra: Record<string, unknown> = {}) {
  return {
    content: [{ type: "text" as const, text: JSON.stringify({ error, next_step, ...extra }) }],
    isError: true,
  };
}

// fail("date must be YYYY-MM-DD (got '11/6')", "Retry with e.g. 2026-11-06.")
```

## On SDK v1

Still on `@modelcontextprotocol/sdk`? Import `McpServer` from
`@modelcontextprotocol/sdk/server/mcp.js`. Recent v1 releases also accept
`z.object(...)` schemas, so everything here applies. Use `registerTool`, not the
deprecated `server.tool` (removed in v2). Fixes for v1 are promised only until at
least late January 2027, so plan the move to v2.

## zod and TS2589

TS2589 ("Type instantiation is excessively deep and possibly infinite") at a
`registerTool()` call usually means two copies of `zod` are installed. Run
`npm ls zod` and align on one zod 4 version, with `overrides` if a dependency pins
another. If only one copy is installed, simplify the types:

- Keep shapes **shallow** - objects of primitives, or arrays of small objects.
  Push complexity into the handler.
- Define big or shared schemas once as a named `z.object(...)` const outside the
  `registerTool()` call instead of inlining them.
- If a single registration still trips, put a targeted `// @ts-expect-error` on
  that line - never a file-wide `// @ts-nocheck`.
