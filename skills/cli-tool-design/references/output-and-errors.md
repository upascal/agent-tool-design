# Output and errors

An agent acts on what it reads and branches on the exit code. This file covers
both: what to print, where, how much, and how to signal failure.

## Contents
- Streams
- Exit codes
- Machine-readable output
- TTY detection
- Output size
- Error messages
- Verbosity

## Streams

**stdout carries the command's product and nothing else** - the data, the result,
the ID of the thing just created.

**stderr carries everything else** - progress, spinners, warnings, deprecation
notices, prompts, logs, and errors.

The test: `tool cmd > out.txt` should leave `out.txt` containing only data, and
`tool cmd --json | jq .` should never fail to parse.

Off-TTY, turn off pagers, spinners, and color entirely. A pager waiting for a
keypress is one of the most common ways a CLI hangs an agent.

Handle a closed pipe quietly. When output is piped to `head`, exit without a
traceback.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success, including "nothing to do" for an idempotent operation |
| 1 | General runtime failure |
| 2 | Usage error: bad flag, missing argument. Common, not universal (`gh` exits 1 for a bad flag and 2 when cancelled), so document yours |
| 3-63 or 79-113 | Your documented application-specific codes |
| 64-78 | BSD `sysexits.h` range (legacy: FreeBSD now discourages new use), if you want shared semantics: 64 usage, 65 bad data, 66 no input, 69 unavailable, 70 internal error, 75 temporary failure, 77 no permission, 78 bad config |
| 124 | Timed out (matches GNU `timeout`) |
| 126, 127 | Reserved by the shell: not executable, not found. Never emit these. |
| 130 | Interrupted by Ctrl-C (128 + signal number) |

**Rules**

1. **Never exit 0 on failure.** This is the single most damaging mistake: the
   caller continues with bad data and no signal anything went wrong.
2. **Separate retryable from permanent failure.** Give rate limits, timeouts, and
   server errors their own code (75 is the conventional choice). An agent should
   retry those and stop on the rest.
3. **Partial failure exits non-zero.** When some items in a batch failed, use one
   documented "partial" code and report per-item results:
   ```json
   {"succeeded": ["a", "b"], "failed": [{"id": "c", "error": {"code": "NOT_FOUND"}}]}
   ```
4. **Document every code** in help or a `help exit-codes` topic.
5. **The exit code is authoritative.** Agents often pipe output through `head` or
   `tail`, which can discard the line that said what went wrong. The code survives.

## Machine-readable output

**Offer `--json` on every command that returns data.**

- **Treat the schema as a public API.** Adding fields is fine. Renaming, removing,
  or changing a type is a breaking change needing a major version or a deprecation
  window. Human-formatted output carries no such promise - which is exactly why a
  separate machine format has to exist.
- **Never mix logs into JSON on stdout.** One stray "Fetching..." line breaks every
  consumer.
- **Streams and large result sets use newline-delimited JSON** (one object per
  line) so consumers can process incrementally. A single top-level array cannot be
  parsed until the last byte arrives.
- **Return meaningful fields, not only opaque IDs.** Names and human-readable
  labels alongside IDs help a model reason about what it is looking at.
- **Consistent shapes across commands.** If `list` returns objects with `id` and
  `name`, `get` returns the same keys for the same resource.
- **Field selection** (`--fields id,name` or `--json id,name`) lets a caller ask
  for only what it needs. If the caller must name fields, list the valid ones in
  the error when they guess wrong.

For plain-text output off-TTY: one record per line, tab-separated, stable column
order, no header unless asked.

## TTY detection

Use it for **presentation**. Never for **meaning**.

| OK to change when stdout is not a terminal | Not OK |
|---|---|
| Color, bold, spinners, progress bars | The data format or schema |
| Pagers | Which fields are present |
| Prompts (fail instead) | Exit codes |
| Column alignment and cell truncation | |

Switching the data format automatically when piped is tempting and contested. The
argument against it: the same command then produces different bytes in a terminal,
in CI, and under an agent, which makes failures hard to reproduce. Keep structured
formats opt-in through `--json`, `--output`, or one agent-mode switch.

## Output size

Large output costs an agent context, and it will react by piping to `head` and
losing whatever it cut. Bound output at the source instead.

- **Default list commands to a limit** (20-50 is typical) with `--limit` to change it.
- **Say when you truncated**, on stderr, with the way to get more:
  `showing 50 of 1,284 - use --limit, --page-token, or --filter`
- **Offer filters and search** so callers do not need to list everything.
- **Summarize success, detail failure.** A test runner should print `262 passed`
  plus the failures, not a line per passing test.
- **Save the full output instead of forcing a choice.** On failure, write the
  complete log to a file and print its path. The caller reads the summary first
  and opens the log only if needed.

## Error messages

Write every error for a reader who will try to fix it without asking anyone.

**Each error says three things:** what was wrong, what was expected, what to run
next.

```
# Unhelpful
Error: 400 Bad Request

# Helpful
error: invalid --since "yesterday"; expected a date like 2026-03-01
```

```
# Unhelpful
Error: not found

# Helpful
error: environment "prd" not found
available: staging, prod
did you mean: prod
```

**In JSON mode, emit a structured envelope on stderr and still exit non-zero:**

```json
{
  "error": {
    "code": "ENV_NOT_FOUND",
    "message": "environment \"prd\" not found",
    "retryable": false,
    "hint": "mytool env list",
    "docs": "mytool help environments"
  }
}
```

- `code` is a stable identifier callers can branch on. Never rename one.
- `retryable` and, for rate limits, `retryAfterSeconds`.
- `hint` holds an exact runnable command where one exists.

**More rules**

- **Validate everything before doing anything.** Report all input problems in one
  pass, before any side effect, so one round trip surfaces every mistake.
- **"Did you mean"** for unknown commands and flags.
- **No stack traces by default.** Show them under `--debug` or write them to a log
  and print the path. An unexpected crash still gets a one-line summary.
- **Collapse repeats.** One line saying "412 files failed with the same error"
  beats 412 lines.

## Verbosity

All diagnostics go to stderr.

| Level | Flag | Shows |
|---|---|---|
| Quiet | `-q` | Errors only |
| Default | | Results; warnings |
| Verbose | `-v` | What the tool is doing |
| Debug | `--debug` | Requests, timings; secrets redacted |

Honor an env var (`MYTOOL_DEBUG=1`) as well, so debugging does not require
changing the command line.
