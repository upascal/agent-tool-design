# Changelog: repo-maintenance

Versioning rules are in the repo [README](../../README.md#versioning). Each version is a GitHub release tagged `repo-maintenance/vX.Y.Z`.

## 0.2.0 — 2027-01-01

Findings: [research/2027-Q1.md](../../research/2027-Q1.md).

Stays `0.x` because the exact review tiers and some structural advice are judgment without a settling source.

- Fixed: nested context files must not contradict each other, because Claude Code does not follow "closest wins"; when to add a line to a context file (§3).
- Fixed: AI approval can count toward GitHub's required approvals where it is turned on, so require a human code owner on tiers 2–3; some AI reviewers do run code (§7).
- Added: limits of Stop hooks (eight blocks in a row) and deny rules (§5); Copilot reads review instructions from the PR's branch (§7); Python's private names need a check behind them (§1).
- Changed: claims about layering cost, large diffs, repeated model runs, false positives, thresholds and drift narrowed to what the sources show. The tier table is labelled a starting point, not a standard.

## 0.1.0 — 2026-12-04

- Initial draft, written from the 2026-Q4 research ([research/2026-Q4.md](../../research/2026-Q4.md), repo-maintenance section). Most guidance rests on practitioner reports (OpenAI, Anthropic, Thoughtworks) and a few 2025–2026 studies rather than controlled trials. The risk-tier table is a synthesis, not a vendor framework. The next quarterly review re-checks it toward 1.0.0.
