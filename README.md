# Agentic tool design

Versioned agent skills for building the tools agents use (MCP servers, command-line tools, packages/libraries) and for maintaining codebases agents work in. Each skill is a `SKILL.md` you can read as a doc or install as an agent skill, and each is reviewed quarterly against primary sources.

| Skill | Use it when | Version |
|---|---|---|
| [`mcp-tool-design`](skills/mcp-tool-design/SKILL.md) | Building or reviewing the tools of an MCP server | see [CHANGELOG](skills/mcp-tool-design/CHANGELOG.md) |
| [`cli-tool-design`](skills/cli-tool-design/SKILL.md) | Building a CLI that people and agents both use | see [CHANGELOG](skills/cli-tool-design/CHANGELOG.md) |
| [`package-design`](skills/package-design/SKILL.md) | Building or publishing a library, SDK or package | see [CHANGELOG](skills/package-design/CHANGELOG.md) |
| [`repo-maintenance`](skills/repo-maintenance/SKILL.md) | Keeping a codebase coherent as agents maintain it: boundaries, context files, gates, review tiers | see [CHANGELOG](skills/repo-maintenance/CHANGELOG.md) |

## Install as Claude Code skills

```bash
git clone https://github.com/upascal/agentic-tool-design ~/src/agentic-tool-design
mkdir -p ~/.claude/skills
ln -s ~/src/agentic-tool-design/skills/* ~/.claude/skills/
```

Claude loads each skill when the task matches its description. Update with `git -C ~/src/agentic-tool-design pull`. To install one skill, link only its folder.

## Versioning

Each skill is versioned on its own, in `metadata.version` in its `SKILL.md`, with its own `CHANGELOG.md`:

- **major**: restructure or removed advice
- **minor**: new or changed advice
- **patch**: wording, fixes, refreshed facts

A `0.x` version means the skill has not yet been checked against sources. `metadata.last_reviewed` is the date of the last quarterly review, whether or not it changed the skill.

## Releases

Every skill version is a [GitHub release](https://github.com/upascal/agentic-tool-design/releases) tagged `<skill>/vX.Y.Z` (for example `cli-tool-design/v0.2.0`), with that version's CHANGELOG entry as its notes. `0.x` versions are marked as pre-releases. Releases are created automatically when a version bump merges to `main` ([workflow](.github/workflows/release-skills.yml)); nobody tags by hand.

To pin a version instead of tracking `main`:

```bash
git -C ~/src/agentic-tool-design checkout cli-tool-design/v0.1.0
```

## Quarterly review

A scheduled task runs on the first of January, April, July and October. It researches all skills in parallel, writes its findings to `research/YYYY-QN.md`, and opens one pull request with the findings and any changes. The procedure, sources and claims checked are in [REVIEW.md](REVIEW.md).

## License

MIT
