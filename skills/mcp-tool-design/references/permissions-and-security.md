# Permissions and security

MCP servers are a live attack surface. The failures that keep recurring are not
exotic: missing token-audience checks, state shared between users, tools labeled
read-only that were not, and input passed to a shell or a database unescaped.

## Contents
- Where enforcement lives
- Per-role tool lists
- Scopes and step-up
- Gating consequential writes
- Untrusted input
- Proving read-only
- Untrusted content in results
- Auth and transport hygiene
- Local servers
- Supply chain
- Sources

## Where enforcement lives

**At the grant, never in the description.** If a caller should not delete, the
credential the server uses for that caller lacks delete permission. A description
that says "do not use this to delete" is a suggestion to a model that may be
following someone else's instructions.

The test: *if this agent goes completely off the rails, what is the worst thing
that survives?* If the answer is "a junk draft," the design is fine. If it is
"deleted production rows," fix the grants.

- Load credentials from server configuration or environment, never as tool
  parameters.
- Request the narrowest upstream scopes the tools need. Read-only by default.
- Never pass the client's token through to upstream APIs. Use the server's own
  credentials for those.

## Per-role tool lists

**If a caller cannot use a tool, do not list it.** A model that can see a tool it
cannot call will try it, fail, and start improvising workarounds. A shorter list
also costs less context and is easier to choose from.

Under the stateless spec, lists vary per *authorization context*, not per
connection, and list results carry cache metadata:

- Mark any role- or user-filtered list as privately cacheable
  (`cacheScope: "private"`), so it is never shared across callers.
- Give role-sensitive lists a short lifetime (`ttlMs` of a minute or a few), so a
  demoted user's host does not show stale tools for long.
- **Always re-check on the call as well.** List filtering is presentation; a
  cached, guessed, or replayed tool name must still be rejected.
- If you expose search-and-execute meta-tools, both halves apply the same
  per-caller check.

Verify by listing tools as each role and comparing. Do not assume.

## Scopes and step-up

- Advertise the minimal set of scopes needed for basic use.
- When a call needs more, respond at the **HTTP layer** with 403 and a
  `WWW-Authenticate: Bearer error="insufficient_scope"` challenge naming every
  scope the operation needs. A failure reported only inside the tool result gives
  the host nothing to act on.
- Not every host will request the extra scope. Name the missing scope in a clear
  error message too.
- If you sell to organizations, support enterprise-managed authorization
  alongside standard OAuth, so their identity provider decides who reaches the
  server. Your server still validates audience and scopes itself.

## Gating consequential writes

Pick one real control for anything destructive or published:

- **Draft, then publish.** The agent creates a draft; publishing is a separate
  tool that re-verifies an elevated scope and that the caller owns the draft.
- **Scratch space.** The agent writes only to tables or a namespace it owns, with
  no permission on the source of truth. Use when no human reviews.

Doing both is usually redundant.

**An in-chat confirmation is not that control.** Elicitation is a good way to ask
"this will cost money, continue?" - but nothing in the protocol proves a human
answered rather than the client or the model. Use it as the UX layer on top of a
server-side gate, never in place of one.

## Untrusted input

Everything the model passes is untrusted user input. It may be text the model
read off a web page ten steps ago.

- **Parameterized queries, always.**
- **Never build a shell command by string concatenation.** Use the library API,
  or pass an argument array. The stronger fix is to construct the call so there is
  no injection surface to validate.
- **Validate in the handler**: canonicalize paths and refuse traversal; reject
  control characters; reject values that start with `-` where they could be read
  as flags.
- **Bound the damage of one call**: row limits, statement timeouts, a cap on how
  many items a single call may change.

## Proving read-only

"Read-only" is a property of the backend role, not of a tool's name or
annotation. Recent advisories covered SQL tools that could read server files and
reach the network, and a git server that executed commands through tools
presented as read-only.

For a Postgres-backed query tool, the role the server connects as should:

- have `SELECT` only, on a dedicated schema or view layer
- not be a member of `pg_read_server_files`, `pg_write_server_files`, or
  `pg_execute_server_program`
- have no access to `dblink`, foreign data wrappers, or untrusted languages
- run with `default_transaction_read_only = on`, as a guard against accidents only:
  any session can switch it off, so the grants above are the real control
- have a `statement_timeout` and a row limit

Test these grants in CI: connect as the role and assert that a write, a file
read, and an outbound connection each fail. The same thinking applies to any
backend - ask what the underlying tool can do, not what your wrapper intends.

## Untrusted content in results

If the server returns text someone else wrote - public filings, issue bodies,
emails, web pages - some of it may be aimed at the agent reading it. You cannot
sanitize this away: the text is the legitimate content.

- **Return it in clearly labeled fields**, as data: `filing.description` inside
  structured content, never interpolated into the server's own messages.
- **Strip control characters and terminal escape sequences** from such fields.
- **Keep the server unable to act on a hijack.** A read-only server limits what
  an injected instruction can do through you.
- **Do not put exfiltration-capable tools next to untrusted-text tools.** A tool
  that fetches URLs or sends messages, in the same server as one that returns
  attacker-influenced text, gives a hijacked agent both halves.
- Never phrase server output as instructions to the model, apart from your own
  error hints.

No protocol-level defense against injection in results exists. Design assuming
the calling agent may be compromised; your grants are the backstop.

## Auth and transport hygiene

- **Validate token audience and issuer on every request.** Accepting a token
  minted for a different service has been the root cause of several real
  vulnerabilities.
- **Never share mutable server or transport objects across callers.** On
  stateless HTTP, construct per-request or per-user state. Shared instances have
  delivered one client's messages to another.
- **If your server is itself an OAuth client**, do not trust an authorization
  server just because an upstream advertises it; bind and verify the issuer.
- **HTTPS on every endpoint that carries a token.**
- **Keep the SDK current.** Treat SDK security releases as you would any
  dependency advisory, and pin versions explicitly.

## Local servers

"It runs on my machine" means it has your credentials, your files, and your keys.

- The stdio transport starts a subprocess with arguments. The protocol
  maintainers treat that command execution as intended behavior; sanitizing is
  the author's job.
- Prefer a remote server with OAuth where you can.
- A local HTTP server must not use wildcard CORS, must require authentication,
  and must not expose debug or environment-dumping tools. A web page in the
  user's browser can otherwise call it.

## Supply chain

- The official registry verifies who owns a namespace. It leaves security scanning
  to package registries and downstream aggregators, and takes down malicious
  servers by hand. Presence there is not a safety claim.
- Publish under a namespace you control and tell users to pin a version or digest.
- Review dependencies and any servers yours wraps before shipping.

## Sources

- MCP specification 2026-07-28: authorization, caching
- MCP security policy (stdio position)
- OWASP MCP Top 10 (beta)
- Simon Willison, "The lethal trifecta" (2025)
- Trail of Bits, prompt injection research (2025)
- SDK and reference-server security advisories, 2026 - check current advisories
  for specifics before citing any
