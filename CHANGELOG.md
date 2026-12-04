# Changelog

Versioning: **major** = restructure or removed advice, **minor** = new or changed advice, **patch** = wording, fixes, refreshed facts. Each release is tagged `vX.Y.Z`. `last_reviewed` in `SKILL.md` is the date of the last review that produced a release.

## 1.1.0 — 2026-12-04

- Examples moved to TypeScript SDK v2 (`@modelcontextprotocol/server`, stable since 2026-07-27) and zod v4; `inputSchema` is now a `z.object(...)`, since raw shapes are deprecated in v2. Source: https://github.com/modelcontextprotocol/typescript-sdk (and `@modelcontextprotocol/server@2.4.0` type declarations).
- Added a note for v1 users (import path; `server.tool` removed in v2).
- TS2589 note: define large schemas as named `z.object` consts (replaces the `ZodRawShape` advice).
- Review procedure: SDK claims to re-verify updated for v2.

## 1.0.0 — 2026-12-04

- Initial public release: scope, naming, descriptions/schemas, bounded output, errors, annotations, security, server instructions, evaluation, zod TS2589 note, review checklist.
