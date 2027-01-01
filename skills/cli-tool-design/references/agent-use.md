# Designing for agent use

Everything in the other references makes a CLI usable by an agent. This file
covers what to add on top, and what the evidence says about ideas that sound good
but are not.

## Contents
- How agents actually use a CLI
- Help text
- Interactive prompts
- Input: flags versus JSON payloads
- Agent mode
- Introspection for large CLIs
- Pipes and composability
- Shipping a skill with the CLI
- CLI, MCP, or skill
- What the evidence does and does not show

## How agents actually use a CLI

1. They guess, using conventions learned from well-known tools.
2. When a guess fails, they read the error.
3. When unsure, they run `--help`.
4. They pipe output through filters to keep it small.
5. They retry.

Design for each step: conventional names, errors that teach, help that leads with
examples, bounded output, and idempotent commands.

## Help text

Agents read `--help` before using an unfamiliar tool, and it works well when the
help contains examples. Write it for a cold reader.

**Order:**

1. One-line description, starting with a verb.
2. Usage synopsis.
3. **Two to five copy-pasteable examples.** Put these near the top; they teach
   more per line than anything else.
4. Flags, each with type, default, and allowed values.
5. Pointers to exit codes and output shape.

```
Deploy a service to an environment.

Usage: mytool deploy --service <name> --env <env> [flags]

Examples:
  mytool deploy --service api --env staging
  mytool deploy --service api --env prod --dry-run
  mytool deploy --service api --env prod --json

Flags:
  --service string   Service name (required)
  --env string       Target environment: staging, prod (required)
  -n, --dry-run      Show the plan without deploying
  --json             Output result as JSON
  --timeout duration Max wait time (default 5m)

Exit codes: 0 ok, 1 failed, 2 usage, 75 retryable. See: mytool help exit-codes
```

**Top-level help is a menu, not a manual.** List command groups with one line each.
Detail lives in each subcommand's own `--help`.

**Policy does not belong in help.** "Always dry-run before deleting" is an
invariant, not a description of a flag. Put those in a skill (see below).

**Print hints at the moment of failure.** A message that tells the caller the
flag to rerun with is the most effective discovery mechanism there is.

## Interactive prompts

An agent cannot answer a prompt. A hidden prompt hangs until the harness times out.

1. Prompt only when stdin **and** stderr are terminals.
2. Every prompt has a flag equivalent.
3. With no terminal and missing input, **fail fast** with exit 2 and name the flag:
   `error: missing --region; pass --region us-east-1 or set MYTOOL_REGION`
4. `--no-input` forces this behavior even in a terminal.
5. Never open a browser or start an interactive login without a terminal. Offer a
   token env var or credential file.

## Input: flags versus JSON payloads

A popular piece of 2026 advice was to take raw JSON payloads instead of bespoke
flags, because agents prefer nested JSON. A small controlled test found the opposite:
across five models, flag-based input was correct every time, while JSON-payload input
failed in some runs for the two smaller models and cost several times more for all
five. Most failures came from shell quoting. In the one model tested on both shells,
the cost gap was far larger on PowerShell than on Bash.

**So:**
- **Typed flags are the primary interface.** They constrain the input space, which
  helps weaker models most.
- **Add a raw payload path only where the data is truly nested** (an API request
  body), as a second option.
- **Let callers sidestep the shell:** accept `--json @file.json` and `--json -` for
  stdin, so the payload never passes through shell quoting.

## Agent mode

Worth having as a **bundle of defaults**, not a separate product. Several shipping
CLIs now have one.

`--agent-mode` or `MYTOOL_AGENT=1` should be equivalent to:

- `--no-input`
- `--no-color`
- `--json` output
- structured error envelopes
- reduced progress chatter

Reachable by env var so a harness sets it once. It changes defaults; it never
changes the schema or the meaning of any output.

It is acceptable to let known harness or CI variables (`CI`, `AI_AGENT`, `CLAUDECODE`
and similar) adjust presentation defaults such as color and prompts, or tighten
confirmations. Do not let them change data. No agent variable is standard yet: check
`AI_AGENT` first, as `gh` does, then tool-specific ones.

## Introspection for large CLIs

`--help` is enough for a small CLI. For a tool wrapping an API with hundreds of
operations, paging through help text is slow and expensive. Add:

| Command | Returns |
|---|---|
| `commands --json` | The full command tree in one call |
| `schema <command>` | Input and output schema for one command |
| `search <keyword>` | Matching commands and help topics |

This is the CLI version of progressive disclosure: the agent finds what it needs
without loading everything. Human-era CLIs do the same thing by grouping commands
(`git` shows common commands first; `kubectl explain` returns schemas on demand).

## Pipes and composability

The real advantage of a CLI over a tool protocol: the caller can filter output
*before* reading it. Agents use this constantly. In one large transcript
analysis about half of agent shell commands used a pipe. Some of that is defensive
truncation of output the CLI should never have printed, sometimes losing the part
that mattered.

**Preserve composability:**

1. One record per line in plain output; stable field order.
2. No decoration, color, or headers in pipes.
3. Read stdin when no file is given; accept `-`.
4. `--quiet` on list commands prints bare IDs, ready for `xargs`.
5. Support null-separated output (`-0`) for filenames.
6. Flush per line when streaming.

**Guard against truncation:**

- Put the final status on stderr and make the exit code authoritative.
- Without `pipefail`, `tool test | head` reports the exit code of `head`. A failing
  command looks like a success. You cannot fix the caller's shell, but you can
  make sure a failure is visible in more than one place and that a full log is
  written to a file whose path you print.

**Build filtering in** (`--filter`, `--fields`, `--jq`) so the caller needs fewer
pipes in the first place.

## Shipping a skill with the CLI

A skill is the cheapest layer: about 100 tokens until it is activated. Use it for
what `--help` cannot express.

Good content for a CLI's companion skill:

- Invariants: "always pass `--fields` on list calls," "dry-run before any mutation."
- Workflow order: which commands come first, what to check between steps.
- Safety rules: "confirm with the user before running delete commands."
- Which exit codes mean retry.
- Known sharp edges.

Keep it short (well under 500 lines). If possible make it installable from the
binary itself (`mytool install-skill`), so the skill and the CLI version stay in step.

## CLI, MCP, or skill

**Build a CLI when** the caller has a shell, the operations compose with other
tools, and output can be large.

**Add an MCP server when** the caller has no shell, or you need per-user OAuth,
tenant isolation, and audit trails. Generate it from the same schema as the CLI,
and expose a small set of task-shaped tools, not one per endpoint.

**Write a skill when** the knowledge is procedure or policy.

**Do not** wrap a CLI the model already knows as an MCP server, and do not expose
both a CLI and an MCP for the same system to one agent without telling it which to
use for what - models tend to fall back to one and ignore the other.

## What the evidence does and does not show

Be honest about this when making design arguments.

- **"CLI is 10-30x cheaper than MCP" is true for naive MCP servers** that load
  dozens of tool schemas upfront. Fewer tools and capped results close most of
  the gap. Tool search alone helps less: it shrinks schemas, not results, and raised
  total cost on some models. A controlled 2026 comparison concluded a CLI is not a
  better interface by default, and that the difference matters less for the newest
  models.
- **Scaffolding matters more than interface.** How the harness manages context
  swamped the CLI-versus-MCP difference in at least one study.
- **Most agent-CLI evidence is thin**: a handful of controlled experiments, each
  narrow, plus practitioner transcripts and vendor posts. Treat specific numbers as
  directional.
- **Model behavior changes fast.** Workarounds for today's weaknesses may be
  unnecessary in a year. Conventions will still be right.

The safe bet is the boring one: a correct, conventional CLI works regardless of
which harness or model calls it.

## Sources

- Anthropic, "Writing effective tools for agents" (2025)
- Justin Poehnelt, "You Need to Rewrite Your CLI for AI Agents" (Mar 2026)
- Waldek Mastykarz, "Don't rewrite your CLI for agents" (Microsoft, Jul 2026)
- Scale Labs, "MCP vs CLI" (Jul 2026)
- Alier Forment et al., "The Scaffolding Matters More Than the Interface" (arXiv 2608.08654, Aug 2026)
- OpenRouter, "MCP vs CLI vs Skills: What Each Costs in Context" (Nov 2026)
- Rok Garbas, "AI agents are your new users" (Feb 2026)
- Armin Ronacher, "Tools: Code Is All You Need" (2025)
- Agent Skills specification - agentskills.io
