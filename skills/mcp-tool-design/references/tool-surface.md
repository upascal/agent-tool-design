# Tool surface: what to build and how to describe it

## Contents
- Scope: tools around tasks
- How many tools
- Consolidating
- Large catalogs
- Designing for code-writing hosts
- Names
- Descriptions and parameters
- Server instructions
- Shipping a skill with the server
- Sources

## Scope: tools around tasks

Start from what users will ask, not from what the upstream API exposes. Write
down 5-15 real requests and design so each takes as few calls as possible.

- Prefer `search_contacts(query)` to `list_contacts()`.
- Prefer `schedule_event` (finds a slot and books it) to `list_users` +
  `list_events` + `create_event`.
- A search server covering several sources usually wants one `search` tool with
  a `sources` parameter, not a tool per source.

**Let the model write the query.** If the server fronts a database or a
query-shaped API, one query tool against a least-privilege backend beats a tool
per question. Models are good at SQL; they are worse at choosing between twenty
near-identical tools. The safety comes from the backend role, not from limiting
what questions can be asked (see `permissions-and-security.md`).

**Tools for agents, not agents as tools.** Do not hide the whole product behind a
single natural-language `ask` tool. The calling agent already holds the user's
context; give it functions it can compose.

## How many tools

- **Aim for 10-15 or fewer per server.** This is a design budget, not a measured
  cliff. Vendor guidance counts every tool the model can see, across servers:
  OpenAI suggests fewer than 20 at the start of a turn, and Anthropic reports worse
  selection past 30-50.
- **Frontier models behind a host's tool search stay accurate on very large
  catalogs.** There the cost is tokens and latency, not wrong picks. Do not treat
  any specific number as a universal accuracy cliff.
- **You share a budget.** Your server is loaded next to others. Some hosts have a
  hard per-request tool limit across all servers combined (VS Code: 128). A lean
  server coexists; a 60-tool server crowds out the rest.
- **Confusability beats count.** Two tools whose descriptions could both answer
  the same request do more damage than ten clearly distinct ones.

## Consolidating

Merge tools that differ only by target or operation behind a constrained
parameter:

```
# Instead of search_issues, search_pull_requests, search_discussions
search(type: "issue" | "pull_request" | "discussion", query, ...)

# Instead of notify_user, notify_channel
notify(target_type: "user" | "channel", ...)
```

Limits of this pattern:

- Do not merge operations with different risk into one tool. Annotations are per
  tool: a tool that both reads and deletes must be annotated as destructive, and
  hosts will treat every call to it that way. Keep reads and writes in separate
  tools; Claude's connector directory rejects catch-all tools that mix them.
- Do not merge until the input schema becomes a union the model has to puzzle
  out. If the parameters for each action barely overlap, they are separate tools.

## Large catalogs

When the surface is truly large (hundreds of operations):

- **Rely on host tool search where it exists.** Several hosts now defer tool
  definitions and search them on demand. That needs nothing from you except good
  names and descriptions, because search matches on them.
- **Or expose a search-and-execute pair**: one tool returns matching operations
  with short descriptions, one executes by name. Two tools regardless of catalog
  size.
  - `search` returns only operations the caller may use.
  - `execute` re-checks authorization for the named operation. A meta-tool that
    skips this is a privilege-escalation path.
- **There is no protocol-standard mechanism yet.** Proposals for grouped or
  progressive tool listing are still in a working group. Gateway products offer
  it as a vendor feature. Do not design around an unshipped primitive.

Costs to know: the first call pays a discovery round trip, and retrieval quality
depends entirely on description quality.

## Designing for code-writing hosts

Some hosts can have the model write a short program that calls tools, so only the
final result enters context. It is often opt-in (experimental and off by default in
Claude Code as of January 2027), so design for direct calls too. It changes what a
good tool looks like:

- **Declare `outputSchema` and return `structuredContent`.** Hosts generate typed
  function stubs from these; without them the model has to parse text.
- **Make tools small and composable**, like library functions: stable return
  shapes, IDs that feed the next call, no prose mixed into data.
- **Keep result shapes stable** across calls and versions. Code written against
  them breaks silently otherwise.

Task-shaped and composable are not in conflict: `search_filings` and
`get_filing` compose well; `handle_user_request` does not.

## Names

- One scheme: snake_case, verb-led (`search_alerts`, `get_forecast`).
- Prefix with the service when users connect many servers
  (`weather_search_alerts`), to avoid collisions.
- Allowed: ASCII letters, digits, `_`, `-`, `.`; unique within the server. The
  spec allows up to 128 characters; stay under 64 for cross-host safety.
- Put the human-readable name in `title`.
- Tool names appear in HTTP headers, gateways, and logs. Never encode user data
  or anything sensitive in one.

## Descriptions and parameters

Write the description as a briefing for a new colleague.

- **Purpose in the first sentence.** Then when to use it, **when not to** and
  which sibling tool to use instead, and what it returns.
- **Front-load.** Hosts truncate long descriptions and tool search indexes the
  opening. Put what matters in the first few hundred characters.
- **Compact beats thorough.** A large study of real tool descriptions found
  nearly all had defects, but fully augmenting them increased steps and caused
  regressions. Fix what is unclear; do not pad.
- **Describe every parameter**: unambiguous name (`user_id`, not `user`), units,
  format. Give an example *value* for anything with a format (a date, an ID).
- **Put rules in the schema, not in prose or worked examples.** Enums, integer
  ranges, patterns, defaults, required fields. Full example calls in a description
  tend to get copied literally, including on cases they do not fit.
- **Keep shapes flat.** Objects of primitives, or arrays of small objects.
- **Still validate in the handler.** The schema checks shape, not meaning.

```
Search active weather alerts by place or keyword. Use for current alerts; for
forecasts use get_forecast. Returns up to `limit` alerts (id, area, severity,
headline) and a total count.
```

## Server instructions

The server's `instructions` field is a short usage strategy the host loads up
front, even when tool definitions are deferred.

- A few lines: the order to call tools in, any multi-step strategy.
- Do not repeat tool descriptions.
- Never tell the model to do things with other servers' tools.

Optional pattern: a cheap `get_help` tool that returns usage docs lets the model
look things up mid-conversation, on hosts without skill support.

## Shipping a skill with the server

When correct use needs procedure - how to trace an entity across amended records,
the editorial flow from draft to review to publish - that knowledge does not
belong in tool descriptions. It belongs in a skill.

A server can now expose skills itself through the skills extension: the host
shows only each skill's name and description and loads the body on demand. Use it
when the procedure belongs to the service and should reach every user of the
server.

- Keep skills about *your* tools. No instructions to call tools outside the server.
- Skill content updates with the server, so it is a place a compromised server
  could inject instructions. Version it and review changes like code.
- Host support is still rolling out. Keep the essentials in `instructions` and
  descriptions so the server works without it.

## Sources

- Anthropic, "Writing effective tools for agents" (2025)
- Anthropic, "Skills over MCP, Tasks and more" (Nov 2026)
- MCP Progressive Disclosure Working Group charter (2026)
- Philipp Schmid, MCP design posts (2026)
- Anthropic tool search docs and OpenAI function calling guide (tool counts)
- Claude connector directory review criteria (separate read and write tools)
- arXiv 2602.14878 (tool description defects), arXiv 2602.00933 (MCP-Atlas)
