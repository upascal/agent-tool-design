# Evaluation

A server is tested by watching agents use it. Unit tests cover the domain logic;
they say nothing about whether a model picks the right tool.

## Contents
- Agent evaluations
- Reading transcripts
- Checks to automate
- Keeping the server current

## Agent evaluations

- **Write realistic multi-step tasks with checkable answers** - "find every
  alert affecting the three counties in this list" - not one-call smoke tests.
- **Run two or three models, including a small one.** Weaker models expose
  surface problems that strong ones paper over, and tool-count effects show up
  there first.
- **Run at least two hosts.** They differ in tool search, deferred loading,
  description truncation, and whether the model sees text or structured content.
- **Run each task several times**; results vary.
- **Verify the end state**, not the agent's account of it.
- **Keep a few tasks held out** so you do not overfit descriptions to the set you
  tune on.
- Use the MCP Inspector for raw calls when isolating a server bug from a model
  behavior.

Measure: task correctness, number of calls, tokens in definitions and in results,
errors, and retries.

## Reading transcripts

| What you see | What it usually means |
|---|---|
| Wrong tool picked | Two descriptions overlap; merge or sharpen the boundary |
| Right tool, wrong parameters | Parameter names ambiguous, or the schema allows too much |
| Repeated failing calls | The error does not say how to recover |
| A call to a tool the caller cannot use | The list is not filtered by role |
| Many calls for one task | Tools mirror endpoints instead of tasks |
| Huge results, then confusion | Output unbounded or too verbose |
| The model re-reads help or instructions | Strategy is unclear; tighten `instructions` or ship a skill |

Fix descriptions and schemas first. That is usually where the gains are. Then
re-run.

## Checks to automate

- Tool list is deterministic and matches a snapshot; changes are deliberate.
- Listing as each role returns the expected, different sets.
- Calling a hidden tool as the wrong role is rejected.
- Every tool has all four annotations.
- Every data tool's `structuredContent` validates against its `outputSchema`.
- No result exceeds the size budget on worst-case inputs.
- The backend role cannot write, read files, or reach the network (for a
  read-only server).
- Hostile inputs are rejected: path traversal, control characters, values
  starting with `-`, SQL metacharacters.

## Keeping the server current

- Track the spec release schedule and the deprecation windows in
  `state-and-protocol.md`.
- Treat SDK security releases as dependency advisories. Pin versions explicitly.
- Result schemas and tool names are a contract. Add fields freely; renaming or
  removing a tool, parameter, or field breaks callers and any code written
  against it.
- Re-run the agent evaluation before and after any change to names,
  descriptions, or schemas.
