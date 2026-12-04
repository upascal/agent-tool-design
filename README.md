# MCP tool design

A practical guide to designing the tool surface of an [MCP](https://modelcontextprotocol.io) server so agents actually use it well: which tools to build, how to name and describe them, how to bound output, how to return errors a model can recover from, and how to evaluate the result.

The guide is [`SKILL.md`](SKILL.md). Read it as a doc, or install it as an agent skill.

## Use as a Claude Code skill

```bash
git clone https://github.com/upascal/mcp-tool-design ~/.claude/skills/mcp-tool-design
```

Claude loads it when you build or review MCP tools.

## License

MIT

## Versioning

See [CHANGELOG.md](CHANGELOG.md). The guide is reviewed quarterly against the MCP spec, SDK releases and host docs ([REVIEW.md](REVIEW.md)); changes land as pull requests and tagged releases. Update an installed copy with `git pull`.
