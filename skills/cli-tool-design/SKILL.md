---
name: cli-tool-design
description: Design guidance for building command-line tools that work well for both humans and LLM agents. Use whenever creating, reviewing, or refactoring a CLI - designing commands and flags, output formats, exit codes, help text, error messages, --json modes, config handling, or making an existing CLI agent-friendly - even if the request is just "write a script with some flags" or "add a subcommand". Also use when deciding whether something should be a CLI, an MCP server, or a skill.
metadata:
  version: 0.2.0
  last_reviewed: 2026-12-04
---

# CLI tool design

How to design a command-line tool that a person can use comfortably and an LLM agent
can use reliably. The two goals mostly coincide: the best CLI for an agent is a
conventional, well-made Unix CLI with a thin layer of agent affordances on top. It is
not a rewrite around agents.

## The core idea

**Conform, don't invent.** With an MCP server you are designing a surface the model
has never seen, so most of the work is explaining yourself. With a CLI the model
arrives with strong priors from `git`, `docker`, `kubectl`, `gh`, and decades of
shell usage. Every flag it can guess correctly (`--json`, `--verbose`, `--dry-run`)
is one fewer `--help` round trip. Surprise is the main cost.

**An agent acts only on what it can read and branches only on the exit code.** It
cannot see a spinner, answer a prompt, or notice that "ERROR" was printed with exit
0. Classic CLI conventions already cover this; agents just raise the price of
breaking them.

## First: should this be a CLI?

| Situation | Build |
|---|---|
| Consumer has a shell (coding agents, CI, developers); operations compose with other tools; output can be large and benefits from filtering before it is read | **CLI** |
| Consumer has no shell (chat apps, hosted agents); needs per-user OAuth, tenant isolation, audit trails; acting on behalf of *other* people | **MCP server** |
| The thing is procedural knowledge - which flags to always use, workflow order, safety rules, house conventions | **Skill** |
| A well-known CLI already exists for the system (`git`, `gh`, `kubectl`, `docker`) | Use it. Don't wrap it in MCP - you pay protocol cost to re-teach what the model knew. |

These are layers, not rivals. A common good outcome: the CLI is the canonical
surface, a skill teaches its invariants, and an MCP server is generated from the
same schema only if shell-less clients need it.

## Design workflow

Work in this order. Each step is cheap to change before the next and expensive after.

1. **Sketch the command tree.** Pick one grammar (`noun verb` or `verb noun`) and one
   verb set. Write the tree out as plain text before any code.
2. **Define the contract for each command.** Inputs (flags, one positional at most),
   what goes to stdout, the `--json` shape, exit codes, whether it mutates.
3. **Write the `--help` text first.** If the help is awkward to write, the interface
   is awkward to use. Lead with examples.
4. **Implement** with an argument-parsing library, never hand-rolled parsing.
5. **Run the review checklist** at the bottom of this file.

## The rules, in four tiers

Apply tiers in order. Tier 0 is non-negotiable for any CLI; tiers 1 and 2 apply
whenever an agent or script will call it, which today means nearly always.

### Tier 0 - Unix baseline

1. **Data to stdout, everything else to stderr.** Progress, warnings, prompts, logs,
   and errors go to stderr so pipes and captured results stay clean.
2. **Exit codes mean something.** 0 success, 1 failure, 2 usage error, a documented
   code for retryable failures, non-zero on partial failure. Never exit 0 on error.
3. **`--help` on every command and `--version` at the root**, both to stdout, exit 0.
4. **Long-form flags for everything**, conventional names, `--` ends option parsing,
   stdin accepted where a file would be.
5. **Never prompt without a TTY.** Every prompt has a flag equivalent. Missing input
   with no TTY fails fast and names the flag to pass.
6. **No decoration off-TTY.** No color, spinners, or pagers when stdout is not a
   terminal. Honor `NO_COLOR`.
7. **No secrets in argv.** They leak through `ps` and shell history.
8. **Predictable config.** Flags > env vars > project config > user config > defaults.

Details: `references/conventions.md`

### Tier 1 - Machine contract

9. **`--json` on every command that returns data**, with a stable schema treated as
   a public API. Newline-delimited JSON for streams.
10. **Structured errors in JSON mode** with a stable code, a message, whether it is
    retryable, and a hint containing a runnable command.
11. **`--dry-run` on every mutating command**; idempotent by default.
12. **Bounded output.** Default `--limit`, field selection, and a truncation notice
    that says how to get more.

Details: `references/output-and-errors.md`, `references/safety-and-security.md`

### Tier 2 - Agent affordances

13. **Typed flags stay the primary input.** Add `--json @file` or `--json -` only
    for truly nested payloads, so callers can avoid shell quoting. Replacing flags
    with one big JSON blob measurably hurts smaller models.
14. **Errors teach.** Say what was wrong, what was expected, and the exact next
    command. Offer "did you mean" and list valid values.
15. **Help is written for a cold reader**: one-line purpose, synopsis, 2-5
    copy-pasteable examples near the top, flags with types and defaults.
16. **Introspection for large surfaces**: a `commands --json` manifest and a
    per-command schema, so an agent can search instead of paging through help.
17. **An agent mode is a bundle of defaults**, reachable by flag and env var:
    no input, no color, JSON, structured errors. It never changes the schema.
18. **Ship a skill with the CLI** for the invariants `--help` cannot convey.

Details: `references/agent-use.md`

### Tier 3 - Longevity

19. **Fast startup**, with no blocking network calls before the command runs.
20. **Version the interface**: commands, flags, exit codes, and JSON schemas are the
    contract. Human-formatted output is not.

Details: `references/testing-and-maintenance.md`

## Standard flags

Use these names and meanings. Agents guess them first.

| Flag | Meaning |
|---|---|
| `-h`, `--help` | Help only. Never repurpose `-h`. |
| `--version` | Version; first line easy to parse |
| `--json` or `-o, --output json` | Machine-readable output |
| `-q`, `--quiet` | Errors only; for list commands, IDs only |
| `-v`, `--verbose` / `--debug` | More diagnostics, on stderr |
| `--no-color` | Disable color (also honor `NO_COLOR`) |
| `--no-input` | Never prompt, even in a TTY |
| `-y`, `--yes` | Assume yes to confirmations |
| `-n`, `--dry-run` | Show what would happen; change nothing |
| `-f`, `--force` | Override a safety *check* (distinct from `--yes`) |
| `--limit`, `--fields` | Bound and shape output |

## When to read which reference

| You are working on | Read |
|---|---|
| Command names, flag naming, subcommand grammar, config files, env vars | `references/conventions.md` |
| stdout/stderr, exit codes, `--json`, error messages, output size | `references/output-and-errors.md` |
| Help text, prompts, agent mode, introspection, pipes, shipping a skill | `references/agent-use.md` |
| Destructive commands, dry-run, retries, injection, credentials, sandboxing | `references/safety-and-security.md` |
| Tests, versioning, deprecation, startup time | `references/testing-and-maintenance.md` |

For a new CLI, read `conventions.md` and `output-and-errors.md` before sketching the
command tree. For a review of an existing CLI, go straight to the checklist and
open a reference only where an item fails.

## Review checklist

**Streams and exit codes**
- [ ] Piping stdout to a file yields only the data - no progress, no warnings.
- [ ] Every failure path exits non-zero; no "error" text with exit 0.
- [ ] Usage errors exit 2; retryable failures have their own documented code.
- [ ] Partial failure exits non-zero and reports per-item results.

**Non-interactive behavior**
- [ ] Running with stdin closed never hangs.
- [ ] Every prompt has a flag; missing input names that flag in the error.
- [ ] No pager, color, or spinner when stdout is not a TTY.
- [ ] Auth works headlessly (token env var or file), not browser-only.

**Machine contract**
- [ ] Every data-returning command supports `--json`.
- [ ] JSON on stdout is never mixed with log lines.
- [ ] Errors in JSON mode carry a stable code and a runnable hint.
- [ ] List commands are bounded by default and say when they truncated.

**Safety**
- [ ] Every mutating command supports `--dry-run`.
- [ ] Re-running a command after success does no harm.
- [ ] `--force` and `--yes` are separate.
- [ ] No secret can be passed as a flag value.
- [ ] No flag on a "read-only" command can execute an arbitrary program.

**Discoverability**
- [ ] `--help` at every level, examples near the top.
- [ ] Unknown commands and flags get a "did you mean".
- [ ] Grammar and verbs are consistent across the whole tree.

**Longevity**
- [ ] `--help` and `--version` return quickly, with no network call.
- [ ] Help text, JSON output, and exit codes are covered by snapshot tests.

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Printing an error and exiting 0 | The caller proceeds with garbage |
| A prompt with no flag equivalent | An agent hangs until timeout |
| Pager or spinner off-TTY | Hangs, or pollutes captured output |
| Secrets as flag values | Visible in `ps`, history, and logs |
| Log lines mixed into `--json` output | Output is unparseable |
| Unbounded list output | Floods context; the agent pipes to `head` and loses the part it needed |
| Two positionals with different roles | Order gets swapped; use named flags |
| Mixed `noun verb` and `verb noun` | Every command becomes a guess |
| One JSON blob replacing all flags | Shell-escaping failures; worse on smaller models |
| Silently changing the data format when piped | Same command, different bytes; hard to debug |
| Update check or network call on every start | Slow, and fails in sandboxes |
| Code-executing flags on read-only commands | Turns an allowlisted command into remote code execution |
| Wrapping a well-known CLI as an MCP server | Pure overhead |
