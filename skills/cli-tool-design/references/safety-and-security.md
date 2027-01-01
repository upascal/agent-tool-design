# Safety and security

A CLI called by an agent is called by something that retries, runs in loops,
passes `--yes` by habit, and may be acting on text an attacker wrote. Design for
that caller.

## Contents
- Dry-run
- Idempotency and retries
- Confirmations
- Atomicity and undo
- Injection
- Prompt injection through output
- Acting with the user's credentials
- Credentials
- Being sandbox-friendly

## Dry-run

**Every mutating command supports `--dry-run`.**

- It validates everything and prints the exact plan, changing nothing.
- Its output has the same shape as the real run, plus a marker (`"dryRun": true`).
- It should catch a hallucinated parameter before that parameter costs data.

The strongest form is plan-then-apply: `plan` writes a plan file and `apply`
consumes it, so what was reviewed is exactly what runs.

## Idempotency and retries

Agents retry constantly. Running a command twice should be safe.

- `create` offers `--if-not-exists`, or the tool uses `apply` semantics (declare
  the desired state; converge to it).
- `delete` of something already gone exits 0, or a distinct documented code.
- Non-idempotent remote operations accept `--idempotency-key`.
- Built-in backoff on rate limits and server errors, with `--retries` and
  `--timeout`. Respect `Retry-After` and expose it in the error.
- Cap the blast radius of one invocation: refuse to delete more than N items
  without an explicit `--max-delete N`.

## Confirmations

The tension: `--yes` exists to skip prompts, and an agent learns to pass it every
time. A single blanket bypass therefore protects nothing.

**Grade by risk:**

| Risk | Behavior |
|---|---|
| Low, reversible | No confirmation |
| Destructive | In a terminal, prompt. Without one, require `--yes` and refuse (never hang) if it is missing. |
| Catastrophic, irreversible | Require a typed value that `--yes` does not satisfy: `--confirm=<resource-name>` |

**Consider refusing `--yes` from a detected agent** on destructive commands. Vercel's
CLI does: the agent gets a `confirmation_required` error with a preview of the effects
and the exact command to run once the user approves, which names the target.

**Keep `--force` and `--yes` separate.** `--yes` answers "are you sure?". `--force`
overrides a safety *check* ("branch not merged", "resource in use"). An agent
passing `--yes` out of habit should not also disable checks.

A flag the caller controls is a guardrail, not a boundary. The real boundary is
permissions and sandboxing in whatever runs the agent. Design the CLI so that
boundary is easy to draw (see "Being sandbox-friendly").

## Atomicity and undo

- Write files to a temp path, then rename.
- Multi-step operations are all-or-nothing, or they report exactly which steps
  completed so a rerun can resume.
- Where cheap, soft-delete with a restore window.
- After a destructive operation, print the inverse: `restore with: mytool restore abc123`.
- State changes are announced. If you changed something, say what.

## Injection

**Treat every input as untrusted.** An argument from an agent may be text it read
off a web page, an issue comment, or a file someone else wrote.

**Shell injection**
- Never build a shell string from input. Never `eval`.
- When you must run another program, pass an argument array, not an interpolated
  string (`subprocess.run([...], shell=False)` and equivalents).

**Argument injection** is the less obvious and more current risk. Security
researchers achieved remote code execution in multiple agent platforms by
injecting *flags* into commands that had been pre-approved as safe - a search tool
with an "execute on each match" flag, a test runner with a custom-executor flag.

For CLI authors this means:

- **A flag that runs an arbitrary program turns a read-only command into a code
  execution primitive.** That includes exec-per-result flags, custom pager or
  editor flags, hooks, and config files that can contain commands.
- Put such capability behind a separately named command, or document it
  prominently as unsafe, so an allowlist can exclude it.
- Honor `--` so a value starting with `-` cannot be read as a flag.
- Keep read verbs and write verbs clearly distinct, and put the verb before any
  flags, so a rule like "allow `mytool get *`" means something. Hosts warn that such
  rules are a convenience, not a security boundary.

**Hardening against hallucinated input**
- Reject control characters.
- Canonicalize paths and refuse traversal outside the intended directory.
- Reject `?`, `#`, and pre-encoded `%` sequences inside resource IDs.
- Fuzz with the mistakes a model makes: invented flags, swapped arguments,
  plausible-but-wrong IDs.

## Prompt injection through output

Anything the CLI prints may be read by a model. If the output contains content
someone else wrote - email bodies, issue text, web pages, log lines, database
fields - it can carry instructions aimed at the agent.

You cannot sanitize this away: the text is the legitimate content. What helps:

- **Delimit untrusted content clearly.** Put it in a labeled JSON field or a fenced
  block, never inline with the tool's own messages.
- **Strip ANSI escapes and control characters** from untrusted fields. Escape
  sequences can hide text from a person while a model still reads it.
- **Never phrase tool output as instructions** unless it is your own hint text.

The threat model to keep in mind: a tool that can read private data, read
untrusted content, and send data somewhere is dangerous in combination. Where a
CLI has all three, make them separately grantable.

## Acting with the user's credentials

An agent runs your CLI with the user's ambient credentials, but its intent may
have come from an attacker's text. Reduce what a misdirected call can do:

- Support read-only and scoped tokens or profiles (`--profile readonly`).
- Require explicit `--account` / `--project` for cross-tenant operations instead
  of silently using "current."
- Tag requests so servers and audit logs can tell automated calls apart.

## Credentials

- **Never accept a secret as a flag value.** Argument lists are visible to other
  processes and saved in shell history.
- Accept secrets by `--token-file`, by stdin (`--token-stdin`), by env var for
  headless use, or from the OS keychain.
- Env vars are inherited by child processes and can end up in logs. clig.dev says not
  to read secrets from them at all; `gh` and others accept them for headless use. If
  you do, prefer short-lived, narrowly scoped tokens, and offer a file or stdin too.
- Redact secrets in all output, including `--debug` and suggested next commands. A
  hint that echoes the caller's own flags can copy a token into the transcript.
- Headless auth must exist. Browser-only login locks out every non-interactive
  caller.

## Being sandbox-friendly

Agent harnesses increasingly run commands in a filesystem- and network-restricted
sandbox. A CLI that fits cleanly inside one gets used; one that does not gets
run with the sandbox off.

- Write only to XDG directories, the working directory, and temp. Default agent
  sandboxes often allow only the last two, so keep working (without a cache, say) when
  an XDG write fails, and let an env var move those directories.
- Do not require writes to `$HOME` at startup.
- Honor proxy env vars.
- No network call unless the command needs one. Offer `--offline` where sensible.
- Keep network destinations predictable and documented.

## Sources

- Trail of Bits, "Prompt injection to RCE in AI agents" (Oct 2025)
- Simon Willison, "The lethal trifecta" (2025)
- Command Line Interface Guidelines - clig.dev
- CWE-78 (OS command injection), CWE-88 (argument injection)
