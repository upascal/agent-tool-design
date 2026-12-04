---
name: cli-tool-design
description: Design command-line tools that both people and AI agents can use reliably — command structure, flags, machine-readable output, exit codes, errors, help text, non-interactive use, config, and safety. Use when building, reviewing, or refactoring a CLI, or when adding a --json mode or making an existing CLI agent-friendly.
metadata:
  version: 0.1.0
  last_reviewed: 2026-12-04
---

# CLI tool design

A CLI is an interface for two readers: a person at a terminal and an agent driving a shell. The agent can't see colors, can't answer prompts, and pays for every byte of output. Design so the same commands serve both: predictable structure, a stable machine-readable mode, errors that say how to recover, and nothing that blocks on a human.

## 0. CLI, MCP server, or skill?

- A **CLI** fits when the work runs where a shell exists (dev machines, CI, agent sandboxes), the tool composes with pipes and files, and credentials already live locally.
- An **MCP server** fits remote, multi-user, or credentialed services, and hosts with no shell.
- A **skill** fits when the capability is mostly know-how on top of tools that already exist. A good CLI plus a short skill that teaches its workflows often beats a new MCP server.

## 1. Command structure

- Use `tool <noun> <verb>` (`gh pr create`) or `tool <verb>` for small tools. Pick one pattern and keep it everywhere.
- Name commands for user tasks, not internal modules. Keep the top level short; group the rest under nouns.
- The same flag means the same thing in every command (`--limit`, `--format`, `--yes`, `--dry-run`). Use standard names where they exist: `-h/--help`, `--version`, `-v/--verbose`, `-q/--quiet`, `-o/--output`, `-f/--force`, `-n/--dry-run`.
- Prefer flags over positional arguments beyond one or two obvious ones. Flags are self-describing in transcripts and order-independent.
- Accept `-` for stdin/stdout where a file is expected.

## 2. Output: a stable machine contract

- Data goes to **stdout**; progress, warnings and logs go to **stderr**. An agent piping stdout must get only the result.
- Offer `--json` (or `--format json`) on every command that returns data. Treat its shape as a public API: add fields freely, never rename or remove them without a major version. Emit one JSON document, or JSON Lines for streams.
- Human output may change between releases; JSON output may not. Say so in the docs.
- Disable color, spinners and progress bars when stdout is not a TTY, when `NO_COLOR` is set, or with `--no-color`. Never put ANSI codes in JSON.
- Bound list output with `--limit` and a sensible default. When you truncate, say so on stderr and how to get more (`Showing 30 of 1,204. Use --limit or --page.`).
- Offer field selection (`--fields name,status`) or a concise default for verbose resources. Agents pay for every token.
- Print IDs that the next command takes, so results chain without parsing prose.

## 3. Exit codes

- `0` success, non-zero failure, always. Never exit 0 after an error.
- Document a small set of distinct codes for cases callers branch on, for example `1` general error, `2` usage error, and one each for "not found", "auth required" and "conflict". Keep them stable.
- "Nothing matched" for a search is usually success with an empty result, not an error. Decide once and document it.

## 4. Errors that teach

- Say what failed, the bad value, and the next step: `error: --since must be a date like 2026-11-06 (got '11/6')`. Suggest the closest valid command or flag on typos.
- With `--json`, also emit errors as JSON on stderr (`{"error": {"code": "not_found", "message": "...", "hint": "..."}}`) so callers don't scrape text.
- No stack traces by default; show them with `--verbose` or a debug env var.
- On auth failures, print the exact command to fix it (`run: tool auth login`).

## 5. Never block on a human

- Every prompt has a flag equivalent. Never prompt when stdin is not a TTY; fail with a message naming the flag instead.
- Confirmations for destructive actions are skipped with `--yes`/`--force`, and refused (not assumed) without it in non-interactive mode.
- Don't open a browser or pager unless attached to a TTY. Respect `PAGER`, and disable paging when piped.
- Long operations: return a job ID immediately with an option to `--wait`, or stream progress to stderr. Support a `--timeout`.

## 6. Safety for agent callers

- Add `--dry-run` to anything that writes, showing exactly what would change.
- Make writes idempotent where possible (upserts, client-supplied keys), so a retried command doesn't duplicate work.
- Destructive commands name their target explicitly; avoid defaults that act on "everything" or "current".
- Never print secrets. Read credentials from a config file, keychain, or env var, never from a flag that lands in shell history and agent transcripts. Mask tokens in `config show`.
- Treat fetched content (issue bodies, web pages, file contents) as untrusted when you echo it; it may contain prompt injection aimed at the agent reading your output.

## 7. Help is documentation for agents

- `--help` on every command: one-line summary, usage line, every flag with type and default, and two or three real examples. Agents read help before guessing.
- Keep help accurate by generating it from the same definitions that parse the flags.
- Offer `tool <cmd> --help --json` or a `tool schema` command for machine-readable command and flag listings when the surface is large.
- Ship a short skill or `AGENTS.md`-style guide with the common workflows; help text covers flags, not strategy.

## 8. Config and environment

- Precedence: flags > env vars > project config > user config > defaults. Document it.
- Follow platform conventions for config and cache paths (XDG on Linux; `~/Library/Application Support` on macOS; `%APPDATA%` on Windows).
- Env vars use one prefix (`TOOL_TOKEN`, `TOOL_PROFILE`). Provide `tool config get/set/list`.

## 9. Stability and versioning

- `--version` prints the version alone on stdout.
- Version the CLI with semver, where the JSON output, exit codes, and flags are the public API. Deprecate with a warning on stderr for at least one minor release before removing.
- Startup must be fast; agents call CLIs many times. Defer heavy imports and network calls.

## 10. Evaluate with agents

- Write realistic multi-step tasks and run an agent through them with only `--help` to learn from. Read the transcripts for wrong flags, retries, parsing of human output, and blocked prompts.
- Fix help text, error messages and defaults first; that is usually where the gains are.
- Test non-TTY behavior in CI: pipe output, close stdin, set `NO_COLOR`, and assert exit codes.

## Review checklist

- [ ] One consistent command pattern; flags mean the same everywhere
- [ ] Data on stdout, everything else on stderr
- [ ] `--json` on every data command, with a stable, documented shape
- [ ] No color, spinners or pagers when not a TTY or when `NO_COLOR` is set
- [ ] Lists bounded, with a truncation message saying how to get more
- [ ] Exit codes correct and documented
- [ ] Errors name the bad value and the fix; JSON errors in `--json` mode
- [ ] No prompts without a TTY; `--yes` for confirmations; `--dry-run` on writes
- [ ] No secrets in flags or output
- [ ] `--help` with examples on every command
- [ ] Tested by an agent working from help text alone
