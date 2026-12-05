# Changelog: package-design

Versioning rules are in the repo [README](../../README.md#versioning). Each version is a GitHub release tagged `package-design/vX.Y.Z`.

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
