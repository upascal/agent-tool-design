# Conventions: commands, flags, and configuration

Conventions work as a zero-cost API. A model has seen the dominant patterns
thousands of times and will guess them before reading your help. Follow what is
common in the wild, even where a style guide would prefer something tidier.

## Contents
- Command structure
- Flags and arguments
- Standard flag names
- Configuration and environment
- File locations
- Sources

## Command structure

**Pick one grammar and never mix.**

| Grammar | Example | Fits when |
|---|---|---|
| `noun verb` | `gh pr create`, `docker container ls` | Many resource types; groups well for discovery. The safer default. |
| `verb noun` | `kubectl get pods` | A small fixed verb set applied across many resource types |

**Use one verb set across every noun.** If one resource has `list`, none has `ls`
or `show-all`. A good default set:

`list` · `get` · `create` · `update` · `delete`

Add domain verbs only when a real operation has no CRUD equivalent (`deploy`,
`rollback`, `login`). If `delete` exists for one noun, an agent will try it on
every noun, so either support it or fail with a clear error.

**Keep the tree shallow.** Two levels (`tool noun verb`) covers most tools. A third
level is acceptable for large surfaces. Deeper than that, discovery costs a help
call per level.

**Bare invocation.** `tool` with no arguments prints short help. If arguments were
required, exit 2. Support both `tool cmd --help` and `tool help cmd`.

## Flags and arguments

**Prefer flags to positional arguments.** A positional is fine for the single
obvious operand (a file, a resource name) or a homogeneous list. Two positionals
with different roles get swapped:

```
# Hard to get right - which is source, which is target?
tool copy prod staging

# Unambiguous
tool copy --from prod --to staging
```

**Every short flag has a long form.** Use long forms in docs, examples, and skills;
they are self-describing. Short forms are a convenience for people at a keyboard.

**POSIX and GNU basics an argument parser gives you for free:**
- Short flags are groupable: `-abc` equals `-a -b -c`.
- `--flag value` and `--flag=value` both work.
- `--` ends option parsing, so a value beginning with `-` cannot become a flag.
- Flags and subcommands are order-independent where possible (a GNU extension; strict
  POSIX puts options before operands).

Use a parsing library (Cobra, clap, Click, Typer, oclif, argparse). It also
generates help, and most suggest close matches. Check what yours covers: argparse
suggests subcommands and choices (3.14+), but not mistyped flags.

**Booleans** are bare flags (`--force`), with a `--no-` form where the default is
on (`--no-color`). Avoid `--flag=true`.

**Enumerated values**: list the valid values in help and in the error on mismatch.

**Repeated values**: accept the flag multiple times (`--tag a --tag b`) and
optionally comma-separated. Pick one and document it.

**Accept stdin.** Where a command takes a file, read stdin when no file is given
and treat `-` as an explicit stdin or stdout placeholder.

## Standard flag names

Reuse these exact names. Do not give them other meanings.

| Flag | Meaning | Note |
|---|---|---|
| `-h`, `--help` | Show help | Reserved. Never use `-h` for "host". |
| `--version` (`-V`) | Print version | First line parseable; version after the last space |
| `--json` / `-o json` | Machine output | See `output-and-errors.md` |
| `-q`, `--quiet` | Suppress non-error output | On list commands, IDs only |
| `-v`, `--verbose` | More detail | To stderr |
| `--debug` | Full diagnostics | Secrets redacted |
| `--no-color` | No ANSI color | Also honor `NO_COLOR` and `TERM=dumb` |
| `--no-input` | Never prompt | Fail instead |
| `-y`, `--yes` | Accept confirmations | |
| `-n`, `--dry-run` | Preview only | Use the long form if `-n` conflicts |
| `-f`, `--force` | Bypass a safety check | Not the same as `--yes` |
| `-o`, `--output` | Output file or format | Be consistent about which |
| `--limit`, `--page-token` | Bound and page results | |
| `--fields` | Select output fields | |
| `--config <path>` | Alternate config file | |
| `--timeout`, `--retries` | Network behavior | |

## Configuration and environment

**Precedence, highest first:**

1. Command-line flags
2. Environment variables
3. Project-level config (in the working directory or repo)
4. User-level config
5. System-level config
6. Built-in defaults

Provide a way to see the result - a `config show` command or the effective values
in `--debug` output - so nobody has to reason about precedence by hand.

**Environment variables**
- Namespace your own: `MYTOOL_TOKEN`, `MYTOOL_REGION`.
- Every commonly set flag should have an env var equivalent, so a harness can
  configure the tool once.
- Honor the shared ones: `NO_COLOR`, `TERM`, `CI`, `PAGER`, `EDITOR`,
  `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`, `TMPDIR`.

## File locations

Follow the XDG Base Directory spec. Do not scatter dotfiles in `$HOME`.

| Purpose | Variable | Default |
|---|---|---|
| Config | `$XDG_CONFIG_HOME` | `~/.config/mytool/` |
| Data | `$XDG_DATA_HOME` | `~/.local/share/mytool/` |
| Cache | `$XDG_CACHE_HOME` | `~/.cache/mytool/` |
| State, logs | `$XDG_STATE_HOME` | `~/.local/state/mytool/` |

Treat an empty variable as unset. On Windows use `%APPDATA%` / `%LOCALAPPDATA%`. On
macOS, CLIs split between `~/.config` (`gh` does this) and `~/Library`; pick one,
document it, and honor the XDG variables if they are set.

Default agent sandboxes may block even these directories, so a failed write here
should not be fatal. A tool that must write to `$HOME` at startup will break.

## Sources

- Command Line Interface Guidelines - clig.dev
- GNU Coding Standards, "Command-Line Interfaces"
- POSIX Utility Syntax Guidelines
- Jeff Dickey, "12 Factor CLI Apps" (2018)
- XDG Base Directory Specification
