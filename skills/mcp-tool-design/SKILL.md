---
name: mcp-tool-design
description: Design guidance for building MCP servers that agents use well - choosing and consolidating tools, names, descriptions and schemas, typed and bounded output, recoverable errors, annotations, per-role tool lists, auth and security, stateless handles and long-running tasks, server instructions, and evaluation. Use whenever building, reviewing, or refactoring an MCP server or its tools, even if the request is just "add a tool" or "wrap this API for Claude". Also use when deciding whether something should be an MCP server, a CLI, or a skill.
metadata:
  version: 2.0.0
  last_reviewed: 2026-12-04
---

# MCP tool design

The tool surface decides how well an agent uses your MCP server. Design it like a
prompt and like an API at once: a few task-shaped tools, descriptions that brief
the model, typed and bounded output, errors that say how to recover, and
permissions enforced where the model cannot talk its way past them.

Written against MCP spec revision `2026-07-28`. Code examples use the TypeScript
SDK; the principles apply to any SDK.

## The core idea

**The model has never seen your server.** A CLI can lean on conventions learned
from `git` and `docker`. An MCP server cannot: everything the model knows about it
arrives at runtime, in names, descriptions, schemas, and results. So the job is to
explain yourself in as few tokens as possible, and to make wrong calls hard to
express.

**The model is not a security boundary.** Anything it passes you may have come
from text an attacker wrote. Anything you tell it not to do, it may do anyway.
Capability lives in grants and scopes, never in descriptions.

## First: should this be an MCP server?

| Situation | Build |
|---|---|
| Remote service; acts for *different* users with per-user auth; users are not developers; host has no shell; SaaS with an API but no CLI | **MCP server** |
| Local, single user, caller has a shell; a good CLI already exists (`git`, `gh`, `docker`, `psql`) | **CLI** - see the companion `cli-tool-design` skill |
| Procedural knowledge: workflow order, house rules, how to do a task | **Skill** - and if it belongs to a remote service, ship it *with* the server |

These are layers, not rivals. MCP pays a real complexity cost to cross a network
and auth boundary. If you never cross it, you are paying for nothing.

## Design workflow

1. **List 5-15 things a user will actually ask for.** Design from tasks, not from
   the upstream API's endpoints.
2. **Sketch the tool list** so each task takes as few calls as possible. Merge
   anything that overlaps.
3. **Write each tool's contract**: description, input schema, output schema,
   annotations, what it returns when it fails.
4. **Decide who can see and call what**, and where that is enforced.
5. **Implement** with handlers that are thin wrappers over testable domain code.
6. **Evaluate with an agent** on multi-step tasks, read the transcripts, fix
   descriptions and schemas first.

## The rules, in four tiers

### Tier 0 - Surface

1. **Few tools, shaped around tasks.** Aim for 10-15 or fewer per server. Do not
   mirror an API one endpoint per tool.
2. **No two tools a model could confuse.** Merge near-duplicates behind an enum
   parameter. Confusability hurts more than count.
3. **Let the model write the query.** One `query` tool over a least-privilege
   backend beats twenty tools that each answer one question.
4. **Consistent verb-led snake_case names**; human-readable name in `title`.
5. **Descriptions are briefings**: what it does, when to use it and when not to,
   what it returns. Purpose first, compact.

Details: `references/tool-surface.md`

### Tier 1 - Contract

6. **Constrain with the schema.** Enums, ranges, formats, defaults. Flat shapes.
7. **Typed output.** Data-returning tools declare `outputSchema` and return
   matching `structuredContent` plus a short text summary. Hosts increasingly have
   the model write code against your tools, and typed results are what makes that
   work.
8. **Bounded output.** Every list has a limit, a cursor, and a truncation message
   saying how to get more. Aim well under 10k tokens per result.
9. **Errors that teach.** Recoverable failures return `isError: true` with what
   was wrong and the next step.
10. **All four annotations, set honestly.** A wrong hint is a correctness bug:
    hosts use them to parallelize and retry calls.

Details: `references/output-and-errors.md`

### Tier 2 - Trust

11. **Enforce at the grant, not the prompt.** The database role, API scope, or
    token decides what is possible.
12. **Hide tools the caller cannot use**, and still re-check on every call.
13. **Gate consequential writes** behind draft-then-publish, an admin scope, or a
    scratch space. A confirmation prompt is UX, not proof a human approved.
14. **Everything inbound is untrusted** - arguments and fetched content alike.
    Parameterize queries, never build shell strings, label retrieved text as data.
15. **Prove read-only below the protocol.** A "read-only" tool over a role that
    can write files or reach the network is not read-only.
16. **Validate token audience and issuer; never share server state across
    callers.**

Details: `references/permissions-and-security.md`

### Tier 3 - Protocol and longevity

17. **No hidden state.** The protocol is stateless; cross-call state travels as an
    explicit handle the model passes back, bound to its owner, with a lifetime.
18. **Long jobs use Tasks** backed by a durable store.
19. **Teach strategy once**: a few lines of server `instructions`, and a skill
    shipped with the server when correct use needs procedure.
20. **Evaluate with agents on real multi-step tasks, in more than one host.**

Details: `references/state-and-protocol.md`, `references/evaluation.md`

## When to read which reference

| You are working on | Read |
|---|---|
| Which tools to build, how many, consolidation, large catalogs, names, descriptions, server instructions, shipping a skill | `references/tool-surface.md` |
| Schemas, `structuredContent`, result size, pagination, formats, errors, annotations | `references/output-and-errors.md` |
| Roles and scopes, per-user tool lists, confirmations, injection, read-only guarantees, auth hygiene, supply chain | `references/permissions-and-security.md` |
| Handles, long-running work, the stateless spec, deprecations, what is changing next | `references/state-and-protocol.md` |
| Writing the code: `registerTool`, zod schemas, the TS2589 workaround | `references/typescript-sdk.md` |
| Testing with agents, reading transcripts, keeping the server current | `references/evaluation.md` |

For a new server, read `tool-surface.md` and `permissions-and-security.md` before
sketching the tool list. For a review, go straight to the checklist and open a
reference only where an item fails.

## Review checklist

**Surface**
- [ ] It should be an MCP server, not a CLI or a skill.
- [ ] Each tool maps to a real user task; none mirror raw endpoints.
- [ ] No overlapping tools; 10-15 or fewer, or a deliberate plan for more.
- [ ] Names consistent and verb-led; `title` set.
- [ ] Every description says when to use, when not to, and what comes back.

**Contract**
- [ ] Every parameter described and constrained by the schema.
- [ ] Data tools declare `outputSchema` and return conforming `structuredContent`.
- [ ] Text `content` and `structuredContent` never disagree or hide facts from each other.
- [ ] Every list bounded, with a truncation message saying how to get more.
- [ ] Recoverable errors return `isError: true` with a next step.
- [ ] All four annotations set, and true.

**Trust**
- [ ] Every capability is enforced by a grant or scope, not a description.
- [ ] The tool list differs per role - verified by actually listing as each role.
- [ ] Every call re-checks authorization, including calls through any meta-tool.
- [ ] Consequential writes have a server-side gate, not only a confirmation prompt.
- [ ] No shell strings; all SQL parameterized; backend role is least-privilege.
- [ ] "Read-only" is proven at the database or OS layer and tested.
- [ ] Retrieved third-party text is returned in labeled fields, as data.
- [ ] Token audience and issuer validated; no secrets in output or tool names.
- [ ] No server or transport object is shared between callers.

**Protocol**
- [ ] No behavior depends on an earlier call the model cannot see.
- [ ] Handles and task IDs are owner-bound and expire.
- [ ] Tool list order is deterministic.
- [ ] `instructions` is a few lines of strategy, not repeated descriptions.
- [ ] Tested with multi-step tasks in at least two hosts.

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| One tool per API endpoint, or auto-generating tools from an OpenAPI spec | Dozens of confusable tools; many calls per task |
| A single `ask_agent` tool wrapping the whole product | Starves the calling agent of the context and control it already has |
| Permissions enforced in descriptions | The model is not an access-control layer |
| Showing tools the caller cannot use | It tries, fails, then improvises workarounds |
| Filtering the tool list but not checking at call time | A cached or guessed tool name still works |
| A write tool marked read-only | Hosts may run it in parallel or retry it |
| "Read-only" server over a powerful backend role | SQL or git can still read files, run programs, reach the network |
| Returning whole upstream objects | One verbose result can cost more than every tool definition combined |
| Facts only in text, or only in `structuredContent` | Hosts differ in which one the model sees |
| Long descriptions "to be safe" | More steps, more cost, measurable regressions |
| Behavior that depends on hidden earlier calls | Breaks on any stateless host or load balancer |
| Treating a confirmation prompt as authorization | Nothing proves a human answered it |
| Exfiltration-capable tools beside untrusted-text tools | A hijacked agent can read and send in one server |
| Wrapping a well-known CLI as an MCP server | Pure overhead unless you cross a user or auth boundary |
