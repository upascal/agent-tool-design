---
name: package-design
description: Design and publish libraries and packages (npm, PyPI, and similar) that people and AI coding agents can use correctly — public API surface, naming, types, errors, docs agents can read, versioning, dependencies, CLI and MCP layers over the library, testing, and secure publishing. Use when creating, reviewing, or refactoring a library or SDK, adding a CLI to a library, or preparing a release.
metadata:
  version: 0.3.0
  last_reviewed: 2027-01-01
---

# Package design

More and more of a library's callers are coding agents. They learn your API from types, docstrings, docs and error messages, and they copy patterns from training data that may be from old versions, or invent functions and package names that don't exist. Design so the obvious call is the correct one, the types say what's allowed, errors tell the caller what to do next, and the docs an agent finds match the installed version.

## 0. Package, CLI, or MCP server?

- A **package** fits reusable logic called from code: parsing, clients for an API, domain models, algorithms.
- If agents mostly perform tasks rather than write code, add a **CLI** (for agents with a shell) or an **MCP server** (for hosts without a shell, or when credentials must stay out of the agent's context). Claude Code's docs, for example, suggest a system's CLI if it has one and MCP if it doesn't.
- Keep the library the core and the CLI and MCP server thin adapters over its public API:
  - They call public library functions, never private ones, so every capability exists in code first.
  - They share config, auth and option names (`timeout_ms=` in code, `--timeout-ms` in the CLI).
  - One error hierarchy, mapped once per adapter: to exit codes and a JSON error under `--json` in the CLI, to `isError` results in MCP.
- Don't expose one tool or subcommand per API endpoint. Group by task; for large APIs let the agent write code against the library instead.
- Split into separate packages (core, CLI, plugins) only when the parts need different dependencies, release cadences or owners. Otherwise ship one package and make the CLI an optional extra (`pip install pkg[cli]`, as `httpx[cli]` does) so library users don't pull in CLI dependencies. Either way, dependencies point from the CLI or MCP layer to the library, never the reverse. In a repo agents maintain, each package is also a context boundary (its own `AGENTS.md`, rules and owners).
- CLI flags, output and exit-code conventions are in the `cli-tool-design` skill; MCP tool design is in `mcp-tool-design`; keeping the repo's structure intact over time is in `repo-maintenance`.

## 1. Public API surface

- Keep it small. Export only what callers need from one entry point (`index.ts`; `__init__.py` with `__all__`). Everything else is private (`_internal/`, no export). In Python, re-exports count as public only when listed in `__all__` or imported as `import x as x`.
- Design around tasks: `client.issues.create(...)` over a generic `request("POST", "/issues", ...)`. Keep a low-level escape hatch for the rest.
- One obvious way to do each thing. Avoid aliases and overlapping functions; agents often pick the wrong one.
- Required inputs are positional or required keyword arguments; options are keyword-only (Python) or one typed options object (JS/TS), with safe defaults. Avoid boolean positional arguments (`fetch(url, True)`).
- Make invalid states unrepresentable: enums or literal types over free strings, typed option objects over loose dicts.
- Side-effect free on import. No network, file writes, or global config at import time.

## 2. Names

- Follow the language's conventions (camelCase in JS/TS, snake_case in Python) and the ecosystem's common verbs (`get`, `list`, `create`, `update`, `delete`).
- Names say what they do and return: `list_open_issues()` over `issues()`. Units in names when they matter (`timeout_ms`).
- Package name, import name, CLI name and repo name match where the registry allows. Agents hallucinate package names, and attackers register the invented ones ("slopsquatting"); a name that's easy to guess correctly is a defense. Check for typo-squats and confusable names before publishing.

## 3. Types are the primary docs

- Ship types: TypeScript declarations, or Python type hints with a `py.typed` marker (rules in the typing spec's "Distributing type information"; only an incomplete stub-only package, `<pkg>-stubs`, puts `partial` in `py.typed`).
- Precise return types, no `any`/`Any` in public signatures. Use overloads or generics where the return type depends on an argument.
- Document every public symbol (docstring/TSDoc): what it does, parameters with units and formats, what it returns, what it raises, and one short example.

## 4. Errors

- Raise specific, documented error types from one base class (`MyLibError` > `NotFoundError`, `RateLimitError`), so callers can catch narrowly. Error classes and codes are public API; say so in your versioning policy.
- Give errors fields an agent can branch on without parsing prose: a stable `code`, the offending `param`, HTTP `status` and a request ID for network clients, and a `doc_url` for the fix.
- Messages say what was wrong, the bad value, and the fix: `ValueError: since must be an ISO date like '2026-11-06' (got '11/6')`.
- Validate inputs at the public boundary and fail fast, before any side effect.
- Never swallow exceptions or return `None` for failure when the caller can't tell why. Chain the cause (`raise ... from e`; `new Error(msg, { cause })`).
- Network clients:
  - Finite timeout and about 2 retries by default, with jittered exponential backoff, all configurable.
  - Retry only what is safe: connection errors, 408, 409, 429 and 5xx. Honor `Retry-After`. Never retry other 4xx or a request whose body or stream can't be replayed.
  - For mutating calls, accept an idempotency key, and document that a connection error leaves the outcome unknown.

## 5. Docs agents can find and trust

- The README opens with install, a working minimal example, and the two or three most common tasks, all copy-pasteable and tested.
- Serve every docs page as Markdown (a `.md` URL and `Accept: text/markdown`). Publish an `llms.txt` index of those pages; an `llms-full.txt` only if the docs are small, since it's a platform convention, not part of the spec. Few `llms.txt` files get fetched, mostly by crawlers rather than AI agents, so don't make it the only route to your docs.
- Ship version-matched Markdown docs inside the package (for example `dist/docs/` with an index), so an agent reads the docs for the version actually installed, offline.
- Give agents a short `AGENTS.md` snippet (or a command that writes one into the user's project) pointing at those docs. Use a skill only for multi-step workflows such as setup or migrations, kept small and tested with an agent.
- For each major version, show the new form next to the old, because agents trained on old code will write the old form. A migration guide, and a codemod where practical, beat a changelog for that.

## 6. Versioning and deprecation

- Use semver and declare what the public API is: everything exported and documented, including error types and codes, and documented behavior.
- Deprecate before removing, and make it visible to both tools and runtime:
  - Python: `@warnings.deprecated("Use x(); removed in 3.0")` (3.13+, or `typing_extensions.deprecated`) so type checkers flag calls. `DeprecationWarning` is hidden by default outside `__main__`, so also document the change and tell users to run tests with `-W error::DeprecationWarning`.
  - TS/JS: a `@deprecated` TSDoc tag (editor strikethrough, static only) plus a one-time runtime `console.warn` or `process.emitWarning`.
  - The message names the replacement and the version that removes it.
- Ship a deprecation in a minor release and remove it in a later major, after at least one minor release with the warning; longer for widely used APIs.
- Treat changes to the public API (exports, types, error classes and codes) as high-risk: they get the stricter review tier in `repo-maintenance`, not the routine one.
- Keep a `CHANGELOG.md` with each release's added, changed, deprecated, removed and fixed items.
- Support only maintained runtimes and test against all of them. As of January 2027: Node.js 22 (until 30 April 2027), 24 and 26 (`"engines": { "node": ">=22.12" }`); Python 3.11–3.15 (`requires-python = ">=3.11"`, no upper bound). Node 20 and Python 3.10 are end-of-life.

## 7. Dependencies

- Few and well-maintained. Every dependency is an install-time cost, a conflict risk and an attack surface.
- Use wide-enough version ranges in libraries (pin in apps, not in libraries). Lockfiles are for your dev and CI, not for consumers.
- Keep optional integrations behind extras (`pip install lib[pandas]`) or peer dependencies, including CLI-only dependencies (`pip install lib[cli]`).
- Don't need install scripts. npm 12, pnpm and Yarn block dependency install scripts by default, and pnpm and Yarn also hold back releases less than a day old.

## 8. Packaging

- JS/TS: ship ESM with an `exports` map and types. ESM-only is fine now: `require(esm)` works unflagged on every supported Node line, as long as entry points avoid top-level `await`. Add CJS only for older runtimes or tools. Set `files` so only build output ships. Mark `sideEffects: false` when true. Ship compiled JS plus `.d.ts`, since Node won't run `.ts` files under `node_modules`, and compile with a Node `module` setting (`node18` or `nodenext`) rather than `moduleResolution: "bundler"`, which lets through code that only works in bundlers.
- Python: `pyproject.toml` with a standard build backend, a `src/` layout, license as an SPDX expression (`license = "MIT"` plus `license-files`, PEP 639) instead of `License ::` classifiers, and wheels for every supported platform when there are native parts.
- A CLI in the same package:
  - npm: a `bin` map with a `#!/usr/bin/env node` shebang. With several bins, name one after the package so `npx <pkg>` resolves.
  - Python: `[project.scripts]` pointing to a `main()` that returns an int exit code. Name the command after the distribution so `uvx <pkg>` works; otherwise users need `uvx --from <pkg> <cmd>`.
- Check the built artifact, not the source tree: install the packed tarball or wheel into a clean environment and run the README example and the CLI's `--help`.

## 9. Secure publishing

- Publish from CI with short-lived OIDC credentials, never from laptops or with long-lived tokens:
  - npm trusted publishing: GitHub Actions, GitLab.com or CircleCI cloud, on hosted runners, with npm ≥ 11.5.1 and Node ≥ 22.14 in the job. Provenance is generated automatically only for public packages built from public GitHub or GitLab repos. Then set the package to "Require two-factor authentication and disallow tokens". New trusted publishers allow only staged publishing by default (`npm stage publish`, npm ≥ 11.15; each release approved with 2FA before it can be installed); keep that default. npm plans to end direct publishing with tokens that bypass 2FA on 28 February 2027.
  - PyPI trusted publishing: GitHub Actions, GitLab, Google Cloud, ActiveState (CircleCI in preview). Bind it to a protected deployment environment and publish attestations.
- A published release can't be taken back once installed, so a person approves every publish (staged publishing on npm, a protected deployment environment on PyPI). Agents can prepare releases, not ship them.
- Turn on 2FA for every maintainer account, preferring passkeys or security keys over TOTP. Protect the release branch and tags.
- Never ship secrets, test fixtures with real data, or `.env` files; review the packed file list in CI.

## 10. Test like a caller

- Tests import the package the way users do (from the public entry point, against the built artifact in CI).
- Run the README and docs examples as tests so they can't rot.
- Type-check the examples, and test the public types themselves (`tsd`, `expect-type`, `mypy`/`pyright` on a usage file).
- Evaluate with an agent: give it realistic tasks, including APIs newer than the model's training data, and compare runs with and without each docs channel (bundled docs, `AGENTS.md`, skill, docs site). Read the transcripts for invented functions, old-version patterns, stale examples and misread errors. Fix the docs, names and error messages first, and rerun when models change.

## Review checklist

- [ ] One entry point; only intended symbols exported; no import-time side effects
- [ ] One obvious way per task; options keyword-only with safe defaults
- [ ] Types shipped and precise (`py.typed`); every public symbol documented with an example
- [ ] Specific error classes with `code`, request ID and `doc_url`; messages give the bad value and the fix
- [ ] Safe retries and finite timeouts by default; idempotency keys for mutations
- [ ] Docs served as Markdown; version-matched docs in the package; `AGENTS.md` snippet
- [ ] CLI/MCP layers are thin adapters over the public API with one error mapping
- [ ] Semver; deprecations visible to type checkers and at runtime, naming the replacement; changelog updated
- [ ] Few dependencies, library-appropriate ranges, no install scripts
- [ ] Supported runtimes current (Node 22+, Python 3.11+) and all tested
- [ ] Built artifact tested in a clean environment
- [ ] Published from CI with trusted publishing; tokens disallowed; no secrets in the package
- [ ] Tested by an agent working from the docs alone
