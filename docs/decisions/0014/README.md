# Extend the project to the whole agent harness

- **Authors** — Kieran Potts [@kieranpotts]
- **Created** — 2027-01-01
- **Decision date** — 2027-01-01
- **PR** — N/A

## Status

ACCEPTED

## Context

This repository began as a bundle of extensions for the
[Pi coding agent](https://pi.dev).

This decision extends the project to the whole agent harness — the software
layer around an LLM that turns it into a stateful, multi-step agent and keeps
it operating within boundaries.

## Decision

The project remains limited to coding agents running in local development
environments. It covers the following areas of the harness.

- **Agent loop and orchestration** — Sending prompts and tool definitions,
  executing tool calls, feeding results back, and deciding when to stop or hand
  off to subagents.

- **Tool dispatch** — Connecting the model to APIs, shells and code runners,
  search, databases, and MCP servers.

- **Context and memory management** — Compacting long transcripts, persisting
  session state, and reading and writing durable files such as project
  instructions and preference notes.

- **Workspace and sandboxing** — Isolating file edits and command execution
  in local sandboxes or containers so mistakes don't wreck the host system.

- **Guardrails and sensors** — Enforcing permissions, approvals, and audit logs,
  and running checks — deterministic (tests, linters, type checkers) or
  inferential (LLM judges) — to catch drift.

The existing extensions remain in scope. They are the at-keyboard layer of
this harness.

Each new component will get its own architecture decision record before it
is built. This decision record sets direction only.

## Consequences

The project becomes the home for harness components, not only extensions.
Over time its structure may grow beyond `src/extensions/`.

For now, the scope of this project remains using a hardened harness for
at-keyboard work, as per [ADR 0004](../0004/README.md). But it is expected
that the project may increasingly support away-from-keyboard workflows. This
will be subject to later decisions.

## Alternatives

**Start a separate repository for the wider harness.** Rejected. Spreading
the harness across more repositories duplicates scaffolding and makes shared
pieces harder to reuse.

## Related decisions

- [ADR 0004: Limit this repository to at-keyboard use](../0004/README.md)
