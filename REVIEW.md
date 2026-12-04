# Quarterly review procedure

Used by the scheduled review agent (and by humans). Goal: keep `SKILL.md` accurate and current — **not** to change it every quarter. "No material changes" is a normal outcome.

## 1. Sources to check (changes since `last_reviewed` in SKILL.md)

- MCP specification changelog and any new spec revision — modelcontextprotocol.io
- TypeScript SDK releases — github.com/modelcontextprotocol/typescript-sdk/releases
- Python SDK releases — github.com/modelcontextprotocol/python-sdk/releases
- Host docs on tool use: Claude Code (tool-result limits, tool search, MCP config), Claude.ai connectors, other major MCP hosts
- Agent Skills format changes (frontmatter fields, install locations)
- Recent writing on agent tool design from Anthropic, OpenAI, and the MCP blog

## 2. Claims to re-verify every time

- TypeScript SDK: v2 (`@modelcontextprotocol/server`) is the stable line; `registerTool` takes `inputSchema` as `z.object(...)` (raw shapes deprecated); `server.tool` removed in v2, deprecated in v1; v1 support window
- Tool name rules: ASCII letters, digits, `_`, `-`, `.`; 1–128 chars
- The four annotations and their meanings/defaults
- Host tool-result truncation (~25K tokens in Claude Code)
- `isError: true` as the way to return recoverable errors
- The zod TS2589 workaround still applies

## 3. Decide

Change something only if a cited source shows the guide is wrong, outdated, or missing something practitioners now broadly need. Prefer editing existing sections over adding new ones; keep SKILL.md compact.

## 4. Output

**If changes are warranted:** open a pull request that
- edits `SKILL.md`, bumps `metadata.version` per the CHANGELOG rules, and sets `last_reviewed` to today
- adds a CHANGELOG entry
- lists in the PR body each change with its source URL, and each re-verified claim with ✓/✗

**If not:** open no PR. Report "No material changes" with the list of sources checked and claims re-verified.
