# Changelog: cli-tool-design

Versioning rules are in the repo [README](../../README.md#versioning). Each version is a GitHub release tagged `cli-tool-design/vX.Y.Z`.

## 0.3.0 — 2027-01-01

Findings: [research/2027-Q1.md](../../research/2027-Q1.md).

First source check. Stays `0.x` because many claims are sound practice without a primary source.

- Changed: what closes the CLI/MCP cost gap (fewer tools and capped results, not tool search alone); the JSON-vs-flags result stated accurately; about half of agent commands use a pipe; an inactive skill costs about 100 tokens.
- Added: agent-detection variables (`AI_AGENT`, `CLAUDECODE`); consider refusing `--yes` from a detected agent on destructive commands.
- Added: redact secrets in suggested commands; clig.dev's advice against secrets in env vars.
- Changed: default agent sandboxes may block XDG directories, so failed writes there must not be fatal. Added macOS and Windows paths.
- Fixed: exit 2 for usage errors is common, not universal; `sysexits.h` is legacy; argparse does not suggest mistyped flags; free option order is a GNU extension; command allowlists are not a security boundary.

## 0.2.0 — 2026-12-04

- Replaced the 0.1.0 draft with the fuller `cli-design` skill: a CLI vs MCP vs skill table, a design workflow, 20 rules in four tiers, standard flags, a review checklist and anti-patterns.
- Added `references/` with detail on conventions, output and errors, agent use, safety and security, and testing and maintenance. SKILL.md says when to read each one.
- Still 0.x: the first quarterly review checks it against sources and brings it to 1.0.0.

## 0.1.0 — 2026-12-04

- Initial draft, written from current practice and not yet checked against sources. The first quarterly review verifies it and brings it to 1.0.0.
