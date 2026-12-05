# Testing, versioning, and performance

A CLI's interface is a contract. This file covers how to keep it: what to test,
what counts as a breaking change, and how to stay fast.

## Contents
- What the contract is
- Tests
- Agent evaluations
- Versioning and deprecation
- Startup time

## What the contract is

**Part of the contract** (changing these breaks callers):

- Command and subcommand names
- Flag names, types, and meanings
- Exit codes
- `--json` output schemas and error codes
- Env var names

**Not part of the contract:**

- Human-formatted output: wording, column widths, colors, tables.

Say so in your docs. Callers who parse the human output have been warned; callers
who use `--json` are protected.

## Tests

**Snapshot tests** for the things callers depend on. Any diff should be a deliberate
decision in review.

- `--help` output at every level
- `--json` output for each command
- Error envelopes for each documented failure

**Schema tests.** Publish a schema for each `--json` shape and validate real output
against it in CI. If the CLI has a `schema` command, test that it matches.

**Exit-code tests** for every documented failure class, including partial failure
and interruption.

**Non-interactive tests.** Run every command with stdin closed and a timeout:

- It never blocks.
- It emits no ANSI codes when stdout is a pipe.
- It starts no pager.

**Stream tests.** Assert that stdout parses as the declared format with nothing
else in it, and that diagnostics landed on stderr.

**Idempotency tests.** Run each mutating command twice; the second run must succeed
and leave the same state.

**Hostile-input tests.** Path traversal, control characters, encoded sequences,
values beginning with `-`, invented flags (to check the "did you mean" path).

## Agent evaluations

If agents are a primary user, test with agents. A small evaluation is enough to
catch most problems and can be run in a day.

- Write a handful of realistic multi-step tasks.
- Run two or three models, **including a small one** - weaker models expose
  interface problems that strong ones paper over.
- Run each several times; results vary.
- Include both Bash and PowerShell if you support Windows. Quoting failures are
  platform-specific.
- Measure: task correctness, number of turns, tokens, number of errors.
- **Verify the end state, not the agent's report of it.**
- Read the transcripts. Where the agent guessed wrong, your naming is off. Where
  it read help repeatedly, your help is unclear. Where it piped to `head`, your
  output is too long.

Rerun the evaluation before and after an interface change. Measure before
rewriting anything on the strength of an argument.

## Versioning and deprecation

Apply semantic versioning to the contract above.

| Change | Version bump |
|---|---|
| New command, new flag, new JSON field | Minor |
| Bug fix, human-output wording | Patch |
| Renamed or removed command or flag, changed exit code, changed or removed JSON field, changed flag meaning | Major |

**Deprecating a flag or command:**

1. Keep it working for at least one major version or a fixed, published window.
2. Warn on **stderr only**, naming the replacement:
   `warning: --foo is deprecated; use --bar`
   A warning on stdout would corrupt piped data. On stderr, an agent reads it and
   adapts.
3. Hide it from help; keep accepting it.
4. Never reuse a removed name with a different meaning.

For a breaking redesign of machine output, add a new format alongside the old
(`--output json-v2`) or a `schemaVersion` field, and deprecate the old one on the
same schedule.

## Startup time

An agent may call a CLI dozens or hundreds of times in one task. Startup cost is
multiplied, and slow calls eat into harness timeouts.

**Working targets** (a rule of thumb, not a published standard):

- `--help` and `--version`: about 100 ms
- Simple local commands: about 200-300 ms

Compiled languages meet this easily. Interpreted ones need care.

**Techniques**

- **Lazy-load.** Import heavy dependencies inside the command that needs them, not
  at the top of the entry point. This is usually the single biggest win.
- **No network at startup.** Update checks and telemetry must not block the
  command. Run them in the background, cache the result, and skip them entirely
  when `CI` is set or there is no terminal.
- **Cache** discovery documents and schemas in the XDG cache directory with a TTL.
- **Add a startup-time regression test** so it stays fixed.
- **For slow-to-initialize backends, consider a daemon** that stays warm between
  invocations, with the CLI as a thin client.
