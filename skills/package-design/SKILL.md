---
name: package-design
description: Design and publish libraries and packages (npm, PyPI, and similar) that people and AI coding agents can use correctly — public API surface, naming, types, errors, docs agents can read, versioning, dependencies, testing, and secure publishing. Use when creating, reviewing, or refactoring a library or SDK, or preparing a release.
metadata:
  version: 0.1.0
  last_reviewed: 2026-12-04
---

# Package design

More and more of a library's callers are coding agents. They learn your API from types, docstrings, README examples and error messages, and they copy patterns they saw in training data, which may be from old versions. Design so the obvious call is the correct one, the types say what's allowed, and the docs an agent can find are current.

## 0. Should this be a package?

- A **package** fits reusable logic called from code: parsing, clients for an API, domain models, algorithms.
- If the main users are agents performing tasks rather than programmers writing code, a CLI or MCP server on top of the package may be what they need. Keep the package the core and those as thin shells over it.

## 1. Public API surface

- Keep it small. Export only what callers need from one entry point (`index.ts`, `__init__.py`, with `__all__`). Everything else is private (`_internal/`, no export).
- Design around tasks: `client.issues.create(...)` over a generic `request("POST", "/issues", ...)`. Keep a low-level escape hatch for the rest.
- One obvious way to do each thing. Avoid aliases and overlapping functions; agents pick between them at random.
- Required inputs are positional or required keyword arguments; options are keyword-only with safe defaults. Avoid boolean positional arguments (`fetch(url, True)`).
- Make invalid states unrepresentable: enums or literal types over free strings, and builders or typed option objects over loose dicts.
- Side-effect free on import. No network, file writes, or global config at import time.

## 2. Names

- Follow the language's conventions (camelCase in JS/TS, snake_case in Python) and the ecosystem's common verbs (`get`, `list`, `create`, `update`, `delete`).
- Names say what they do and return: `list_open_issues()` over `issues()`. Units in names when they matter (`timeout_ms`).
- The package name, import name and repo name match where the registry allows it. Check for typo-squats and confusable names before publishing.

## 3. Types are the primary docs

- Ship types: TypeScript declarations, or Python type hints with a `py.typed` marker. Agents read signatures before docs.
- Precise return types, no `any`/`Any` in public signatures. Use overloads or generics where the return type depends on an argument.
- Document every public symbol with a docstring/TSDoc: what it does, parameters with units and formats, what it returns, what it raises, and one short example.

## 4. Errors

- Raise specific, documented error types from one base class (`MyLibError` > `NotFoundError`, `RateLimitError`), so callers can catch narrowly.
- Messages say what was wrong, the bad value, and the fix: `ValueError: since must be an ISO date like '2026-11-06' (got '11/6')`.
- Validate inputs at the public boundary and fail fast, before any side effect.
- Never swallow exceptions or return `None` for failure when the caller can't tell why. Attach the underlying cause (`raise ... from e`, `{ cause }`).
- Retries and timeouts for network clients are on by default, bounded, and configurable.

## 5. Docs agents can find and trust

- The README opens with install, a working minimal example, and the two or three most common tasks, all copy-pasteable and tested.
- Keep one canonical, current docs site. Consider publishing an `llms.txt` (and a full-text `llms-full.txt`) so agents can fetch the docs in one request.
- Say clearly what changed in each major version and show the new form next to the old, because agents trained on old code will write the old form. A migration guide beats a changelog for that.
- Ship a short skill or `AGENTS.md` section for non-obvious workflows and pitfalls.

## 6. Versioning and deprecation

- Use semver. The public API is everything exported and documented, including error types and documented behavior.
- Deprecate before removing: emit a runtime warning (`DeprecationWarning`, `console.warn` once) naming the replacement, keep it for at least one minor release, and remove in the next major.
- Keep a `CHANGELOG.md` with each release's added, changed, deprecated, removed and fixed items.
- State the supported runtimes (Node, Python versions) and test against all of them.

## 7. Dependencies

- Few and well-maintained. Every dependency is an install-time cost, a conflict risk and an attack surface.
- Use wide-enough version ranges in libraries (pin in apps, not in libraries). Lockfiles are for your dev and CI, not for consumers.
- Keep optional integrations behind extras (`pip install lib[pandas]`) or peer dependencies.

## 8. Packaging

- JS/TS: ship ESM with an `exports` map and types; add CJS only if your users need it. Set `files` so only build output ships. Mark `sideEffects: false` when true.
- Python: `pyproject.toml` with a standard build backend, a `src/` layout, wheels for every supported platform when there are native parts.
- Check the built artifact, not the source tree: install the packed tarball or wheel into a clean environment and run the README example.

## 9. Secure publishing

- Publish from CI, not laptops, with short-lived credentials: npm trusted publishing with provenance, and PyPI trusted publishing (OIDC). No long-lived tokens in CI secrets where avoidable.
- Turn on 2FA for every maintainer account. Protect the release branch and tag.
- Never ship secrets, test fixtures with real data, or `.env` files; review the packed file list in CI.
- Don't run install scripts unless unavoidable.

## 10. Test like a caller

- Tests import the package the way users do (from the public entry point, against the built artifact in CI).
- Run the README and docs examples as tests so they can't rot.
- Type-check the examples, and test the public types themselves (`tsd`, `expect-type`, `mypy`/`pyright` on a usage file).
- Evaluate with an agent: give it realistic tasks and only your docs, and read the transcripts for invented functions, old-version patterns and misread errors. Fix the docs and names first.

## Review checklist

- [ ] One entry point; only intended symbols exported; no import-time side effects
- [ ] One obvious way per task; options keyword-only with safe defaults
- [ ] Types shipped and precise; every public symbol documented with an example
- [ ] Specific error classes; messages give the bad value and the fix
- [ ] README example works from a clean install; docs current, `llms.txt` considered
- [ ] Semver; deprecations warn and name the replacement; changelog updated
- [ ] Few dependencies with library-appropriate ranges
- [ ] Built artifact tested in a clean environment on every supported runtime
- [ ] Published from CI with trusted publishing and provenance; no secrets in the package
- [ ] Tested by an agent working from the docs alone
