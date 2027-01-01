# Output, errors, and annotations

What a tool returns usually costs more context than its definition. In one
measured comparison a single verbose result used more tokens than all 46 tool
definitions of the server that produced it. Design results as carefully as inputs.

## Contents
- What to return
- Typed results
- Bounding output
- Formats
- Host limits
- Errors
- Annotations
- Sources

## What to return

- **Return what the model reasons about next**: names, status, short IDs that feed
  the next call. Drop internal UUIDs, MIME types, raw URLs, and nested metadata
  unless a later call needs them.
- **Return names alongside IDs.** Models reason better over human-meaningful
  fields.
- **For writes, return the changed object**, so no follow-up read is needed.
- **Facts, not judgment.** Return data and computed results (sums, diffs,
  filters). Leave interpretation and recommendations to the model and user.
- **Never put secrets in output.**

## Typed results

Every tool that returns data should declare an `outputSchema` and return
`structuredContent` that conforms to it exactly.

Why it matters now: hosts that have the model write code against tools generate
typed stubs from the output schema, so the model can filter and join results in a
sandbox instead of reading them into context.

Hosts differ in what they show the model: some pass only the text `content`,
code-execution runtimes take `structuredContent`. The spec's handling of the two
is acknowledged as unsettled. Until it settles:

- Return **both**: conforming `structuredContent`, and a compact text `content`
  (counts, the first rows, the next cursor). The spec suggests the full serialized
  JSON as text, for older clients; do that when the result is small. Never leave
  `content` empty: some hosts show the model nothing else.
- Neither may contain a fact the other audience needs and lacks.
- They must never disagree.
- Keep the schema stable across calls. Additive changes only.

## Bounding output

- **Every list has a `limit`** with a sensible default (20-50) and a maximum.
- **Paginate with an opaque cursor** that encodes all pagination state in one
  string. It keeps the schema simple and stops the model from inventing offsets.
- **Say when you truncated and how to get more**:
  `Showing 10 of 1,240. Narrow with severity= or pass cursor=...`
- **Offer filters and search** so callers rarely need to list everything.
- **Offer field selection or a detail level** for verbose resources:
  `fields`, or `response_format: "concise" | "detailed"` defaulting to concise.
- **Large artifacts go behind a reference** - a resource link, URL, or handle -
  not inline.
- **Target under about 10k tokens per result.** Do not design to a host's maximum.

## Formats

- Tabular data in text content: prefer TSV with a header row. It avoids JSON's
  repeated keys and most of CSV's quoting, so it costs fewer tokens.
- Do not pretty-print large JSON; indentation is paid for in tokens.
- Keep field order stable.

## Host limits

Hosts handle oversized results differently, and the behavior changes. Do not rely
on any of it; these are here so the numbers are not a surprise. As of January
2027, per Claude Code's documentation:

| Behavior | Value |
|---|---|
| Warning threshold for a tool result | 10,000 tokens |
| Default maximum (`MAX_MCP_OUTPUT_TOKENS`) | 25,000 tokens |
| Over the maximum, or a text result over 50,000 characters | Saved to a file the agent can read in parts, not truncated |
| Server instructions, and descriptions of tools loaded up front | Cut at 4,096 characters |
| Descriptions of tools loaded through tool search | Cut at 16,384 characters; search reads only the first 4,096 |

Other hosts truncate, reject, or summarize. A result that fits comfortably is the
only portable design.

## Errors

Return failures the model can fix as a tool result with `isError: true`. Do not
throw for these, and do not hide an error inside a normal-looking result.

Each error says what was wrong, the offending value, a valid example, and the
next step:

```json
{
  "error": "date must be YYYY-MM-DD (got '11/6')",
  "next_step": "Retry with e.g. 2026-11-06."
}
```

```json
{
  "error": "environment 'prd' not found",
  "available": ["staging", "prod"],
  "next_step": "Retry with one of the available values."
}
```

- **Never return a bare status code or a stack trace.**
- **Validate everything first** and report all input problems at once, before any
  side effect.
- **Say whether retrying can help.** Rate limits and timeouts are worth a retry;
  a missing permission is not.
- **Include partial results** when you have them, and say which part failed.
- **Missing permission** is the exception to "tool result": signal an
  insufficient scope at the HTTP layer so the host can request it (see
  `permissions-and-security.md`), and name the missing scope in the message.

## Annotations

Set all four on every tool, explicitly.

| Annotation | Meaning |
|---|---|
| `readOnlyHint` | Changes nothing anywhere |
| `destructiveHint` | May delete or overwrite (meaningful only when not read-only) |
| `idempotentHint` | Repeating the same call has no further effect |
| `openWorldHint` | Touches external systems or content (web, third-party APIs) |

**Unannotated tools are assumed to be the riskiest case**, which causes needless
confirmation prompts.

**A wrong annotation is a correctness bug, not a cosmetic one.** Hosts act on
them: read-only calls may be run in parallel with each other, and read-only or
idempotent calls may be retried automatically after a dropped connection. A write
tool marked read-only can therefore run concurrently or twice.

**Annotations grant nothing.** They are hints for host UX. They do not replace
authentication, scope checks, input validation, or a gate on irreversible
operations.

**Prefer idempotent write designs** - upserts, client-supplied keys - so a retry
is harmless and the hint can honestly be true.

## Sources

- MCP specification 2026-07-28: tools, structured content, annotations
- Claude Code documentation: MCP output limits
- OpenAI developer documentation: MCP server annotation requirements
- pgEdge, "Lessons Learned Writing an MCP Server for PostgreSQL" (TSV vs JSON)
- OpenRouter, "MCP vs CLI vs Skills: What Each Costs in Context" (Nov 2026)
- Anthropic, "Writing effective tools for agents" (2025)
