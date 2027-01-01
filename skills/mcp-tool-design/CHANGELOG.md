# Changelog: mcp-tool-design

Versioning rules are in the repo [README](../../README.md#versioning). Each version is a GitHub release tagged `mcp-tool-design/vX.Y.Z`. Versions 1.0.0 and 1.1.0 also carry the older repo-wide tags `v1.0.0` and `v1.1.0`.

## 2.1.0 — 2027-01-01

Findings: [research/2027-Q1.md](../../research/2027-Q1.md).

- Changed: 10–15 tools per server is a design budget, not a measured limit. The study behind "safe for every model" withdrew that analysis.
- Fixed: the official registry does not screen packages for malware.
- Fixed: `default_transaction_read_only` guards against accidents only; grants are the control.
- Changed: the consolidation example no longer mixes reads and writes, and reads and writes go in separate tools.
- Changed: TS2589 is usually a duplicate `zod`; check that before simplifying schemas.
- Added: the SDK checks token audience only when `expectedResource` is set; `scopeChallenge` for per-tool step-up; the v1 support window.
- Changed: Claude Code limits refreshed (January 2027); code-writing hosts described as often opt-in.
- Changed: text `content` must never be empty, and the skill says where its compact-text advice departs from the spec. Prefer TSV for tables; the unsourced CSV figure is gone.
- Changed: watch list refreshed; the "structured failure classes" row is removed because no proposal was found.

## 2.0.0 — 2026-12-04

Restructure: `SKILL.md` is now a short core (decision table, workflow, 20 rules in four tiers, checklist, anti-patterns) and the detail lives in `references/`. All 1.1.0 advice is kept unless listed under "Changed".

Added
- Typed output: data tools declare `outputSchema` and return conforming `structuredContent` plus a compact text summary, for hosts that run code against tools.
- Per-role tool lists: filter at list time, mark filtered lists private with a short lifetime, and always re-check on the call.
- Step-up authorization at the HTTP layer; token audience and issuer validation; no server state shared across callers.
- Gating consequential writes (draft-then-publish or scratch space); a confirmation prompt is not an authorization control.
- Proving read-only at the database or OS layer, with a Postgres role checklist.
- Handling untrusted third-party text in results.
- Stateless-spec guidance: owner-bound handles with lifetimes, Tasks for long jobs, deterministic list order, deprecated features, a watch list.
- Large catalogs (host tool search, search-and-execute meta-tools) and consolidation limits.
- Shipping a skill with the server.
- Evaluation: transcript-reading table and checks to automate.

Changed
- Tool count: "under ~20" is now "10–15 or fewer per server", framed as model- and host-dependent, not a universal cliff.
- Descriptions: put constraints in the schema and avoid worked example calls; example *values* for formatted parameters stay.
- Annotations: a wrong hint is treated as a correctness bug, since hosts use hints to parallelize and retry.
- Output: target under ~10K tokens; host limits moved to a dated table.
- Section 0 expanded into an MCP / CLI / skill decision table that points to the companion `cli-tool-design` skill.

Sources: MCP specification 2026-07-28 and changelog (modelcontextprotocol.io); MCP blog and working-group pages; Anthropic "Skills over MCP, Tasks and more" (2026-11-24); Claude Code MCP docs; OpenAI MCP server docs; arXiv 2602.14878, 2606.30317, 2602.00933. Several items came from secondary sources and are listed in the repo REVIEW.md for confirmation.

## 1.1.0 — 2026-12-04

- Examples moved to TypeScript SDK v2 (`@modelcontextprotocol/server`, stable since 2026-07-27) and zod v4; `inputSchema` is now a `z.object(...)`, since raw shapes are deprecated in v2. Source: https://github.com/modelcontextprotocol/typescript-sdk (and `@modelcontextprotocol/server@2.4.0` type declarations).
- Added a note for v1 users (import path; `server.tool` removed in v2).
- TS2589 note: define large schemas as named `z.object` consts (replaces the `ZodRawShape` advice).
- Review procedure: SDK claims to re-verify updated for v2.

## 1.0.0 — 2026-12-04

- Initial public release: scope, naming, descriptions/schemas, bounded output, errors, annotations, security, server instructions, evaluation, zod TS2589 note, review checklist.
