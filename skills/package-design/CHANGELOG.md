# Changelog: package-design

Versioning rules are in the repo [README](../../README.md#versioning). Each version is a GitHub release tagged `package-design/vX.Y.Z`.

## 0.3.0 — 2027-01-01

Findings: [research/2027-Q1.md](../../research/2027-Q1.md).

Stays `0.x` because 12 claims are judgment without an adequate source.

- Fixed: `partial` in `py.typed` is only for incomplete stub-only packages (§3); `llms.txt` is fetched mostly by crawlers, not coding agents (§5); the CLI-first advice is Claude Code's, not every host's (§0).
- Changed: npm 12, pnpm and Yarn all block dependency install scripts by default; pnpm and Yarn hold back releases less than a day old (§7).
- Changed: npm staged publishing is the default for new trusted publishers and needs npm ≥ 11.15; npm targets 28 February 2027 to end direct publishing with tokens that bypass 2FA (§9).
- Changed: Node.js 22 support ends 30 April 2027 (§6).
- Added: one typed options object in JS/TS (§1); ship compiled JS with a Node `module` setting (§8).

## 0.2.0 — 2026-12-04

First source check (findings in [research/2026-Q4.md](../../research/2026-Q4.md)). Stays `0.x` because about 20 claims are sound practice without a primary source yet.

- Added: library → CLI → MCP layering, with one error hierarchy mapped to exit codes, JSON errors and MCP `isError` (§0), and CLI packaging via npm `bin` and Python `[project.scripts]` (§8).
- Added: machine-readable error fields (`code`, `param`, request ID, `doc_url`), safe-retry rules, `Retry-After`, idempotency keys (§4).
- Changed: docs guidance now centers on Markdown per page and version-matched docs shipped in the package with an `AGENTS.md` pointer; `llms-full.txt` noted as a convention, not spec; skills reserved for workflows (§5).
- Changed: deprecation via `@warnings.deprecated` / TS `@deprecated` plus runtime warning; note that `DeprecationWarning` is hidden by default (§6).
- Added: current runtime floors (Node 22.12+, Python 3.11+) (§6).
- Changed: npm trusted publishing details (providers, version requirements, provenance limits, "disallow tokens", staged publishing); PyPI providers and attestations; passkeys over TOTP (§9).
- Added: ESM-only is viable via `require(esm)`; PEP 639 license metadata; consumer-side install-script and release-age controls; slopsquatting risk (§2, §7, §8).
- Added: public API changes are a high-risk review tier; a person approves every publish; when to split into several packages versus one package with a CLI extra, with dependencies always pointing CLI/MCP → library; pointer to the new `repo-maintenance` skill (§0, §6, §9).
- Changed: review checklist updated to match.

## 0.1.0 — 2026-12-04

- Initial draft, written from current practice and not yet checked against sources. The first quarterly review verifies it and brings it to 1.0.0.
