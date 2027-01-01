# State and protocol

The current spec revision is `2026-07-28`. Its biggest change for server authors
is that the protocol core is stateless. This file covers what that means for
design, and what is expected to change next.

## Contents
- What stateless means
- Handles
- Long-running work
- Protocol details that affect design
- Deprecated features
- Host support varies
- Watch list
- Sources

## What stateless means

There is no session handshake and no session ID. Any request can land on any
server instance. Servers scale like ordinary web services.

The state did not disappear. It moved - into explicit handles the model passes
back, or into a store you own. Two consequences:

- **Never hold conversation state in server memory.** It will not survive a
  restart or a second instance.
- **Never make behavior depend on an earlier call the model cannot see.** If
  `checkout` only works after `add_item`, that dependency must be visible as an
  argument.

This is a bet on MCP as a remote, hosted protocol. If you are building something
purely local, ask again whether it should be an MCP server.

## Handles

When tools share state - a draft, a job, a cart, a query result - one tool
returns an explicit handle and later calls take it as an argument.

```
create_draft(...)        -> { draft_id: "d_8f2k", expires_at: "..." }
update_draft(draft_id, ...)
publish_draft(draft_id)  -> re-checks scope and ownership
```

- **The model sees the handle and threads it between calls.** This works better
  than hidden transport state, and it reads clearly in transcripts.
- **Bind every handle to its owner.** Store the authorization context with it and
  reject use by anyone else. This is the stateless equivalent of a session mix-up.
- **Give handles a lifetime** and say what it is in the tool description.
- **Make them unguessable**, and treat a handle as an identifier, not as proof of
  permission. Check scope on every call that takes one.

## Long-running work

Anything that may outlast a normal request - roughly more than 30 seconds - should
use the Tasks extension rather than holding a connection open.

- The client polls for status and result.
- Back each task with a durable store keyed by task ID, since any poll can reach
  any instance.
- Bind tasks to their owner, exactly as handles.
- **Feature-detect.** Not every host supports Tasks. Offer a fallback: return a
  job handle and a `get_job_status` tool.

Server-initiated interaction mid-call (asking the user a question) now happens by
returning an "input required" result that the client answers and retries, not by
the server calling the client. Use elicitation for confirmations and missing
values; see `permissions-and-security.md` for why it is not an authorization
control.

## Protocol details that affect design

- **Return lists in deterministic order.** Hosts cache prompts; a tool list that
  reorders between requests defeats the cache. Do not reshuffle between releases
  without reason.
- **List results carry cache metadata.** Set a lifetime and scope on them;
  anything filtered per user is private (see `permissions-and-security.md`).
- **Tool names and methods travel in HTTP headers** on the streamable transport,
  visible to gateways and logs. Keep anything sensitive out of names.
- **Use the date-based version** when stating what you support. "MCP 2.0" is a
  nickname.

## Deprecated features

Do not build new work on these. They remain for a minimum 12-month window from
the 2026-07-28 revision:

- Roots
- Sampling
- Logging
- Dynamic client registration (client ID metadata documents replace it)
- The older HTTP+SSE transport (already eligible for removal)

## Host support varies

The spec and what hosts implement are different things. Before relying on a
feature, check the hosts you care about:

- Tasks, elicitation, and skills-over-MCP are generally available or in beta in
  some hosts and absent in others.
- Hosts differ in whether the model sees text content, structured content, or
  both.
- Hosts differ in tool limits, description truncation, and result-size handling.

Design so the server degrades gracefully: core workflows work with plain tools,
and extensions improve them.

## Watch list

Things that could change this guidance. Check at each review.

| Item | Why it matters |
|---|---|
| Next spec release, planned for 2027-03-30 (releases now follow a roughly six-month cadence) | Baseline for everything here |
| Progressive disclosure (working group still exploring; a grouping convention is only proposed) | Would give large servers a standard way to reveal tools in stages |
| Tool result shape (text vs structured content) | May redefine the both-fields rule in `output-and-errors.md` |
| Tasks moving from an extension into the core | Would make long-running work a baseline feature |
| Structured authorization denials (SEP-2643) | Servers explain why a request was refused and how to fix it |
| Events extension (official, in beta) leaving beta | Push triggers such as "new record posted" |
| File transfer extension (experimental, already used by Claude) becoming stable | Move large files without routing them through context |
| OWASP MCP Top 10 leaving beta | A citable security baseline |

## Sources

- MCP specification 2026-07-28 and changelog - modelcontextprotocol.io
- MCP blog: 2026-07-28 release notes; release cadence
- MCP roadmap and working-group pages
