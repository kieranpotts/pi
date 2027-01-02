# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

For user-facing requirements, installation, and usage, see the
[README](./README.md). The following documentation is for maintainers and
contributors to this project.

> [!NOTE]
> This project is closed to external contributions at this time.
> It is the author's personal and experimental agent harness infrastructure,
> and is not intended for wider distribution.

- [**🛠️ Development tools and methods**](./docs/development/) — How to set up a
  local working environment, write and test extensions, and commit changes.

- [**🎨 Style guide**](./docs/style/) — Coding conventions and other style rules
  that are unique to this project.

- [**📅 Changelog**](./CHANGELOG.md) — A high-level history of the extensions
  bundle.

## Workflow artifacts

- [**💡 Product ideas**](./docs/ideas/) — Write a product requirements document
  (PRD) when you need to decide whether a change is worth making. Describe the
  problem, desired outcome, and proposed requirements. Record the decision,
  including the reasons for rejecting an idea.

- [**🔬 Research reports**](./docs/research/) — Cite external evidence when
  the project's code and documentation leave a question unanswered and the
  answer affects a decision.

- [**📜 Architecture decision records**](./docs/decisions/) — Record significant
  technical choices, the alternatives, and their consequences. Write an ADR
  before building any new harness component, as agreed in
  [ADR 0014](./docs/decisions/0014/README.md).

- [**🗺️ Delivery plans**](./docs/plans/) — Write a plan when you need to
  coordinate large pieces of work. Link to the relevant requirements and
  decisions, and show which tasks depend on others.

- [**📋 Requirements specification**](./docs/specs/) — Update the specification
  in the same change as the behavior it describes. Review the proposed wording
  in the implementation diff.

### Where to document changes?

| Change                             | PRD | ADR       | Plan      | Spec |
| ---------------------------------- | --- | --------- | --------- | ---- |
| Fix restoring specified behavior   | —   | —         | —         | —    |
| Small behavior change              | —   | —         | —         | Yes  |
| Significant internal design change | —   | Yes       | If needed | —    |
| Substantial new feature            | Yes | If needed | If needed | Yes  |
| New harness component              | Yes | Yes       | If needed | Yes  |
| Large refactor preserving behavior | —   | If needed | If needed | —    |
| Rejected product idea              | Yes | —         | —         | —    |

## Implementing a change

Add or update tests for the affected behavior. Keep the specification and
the extension's README in sync with the implementation. Record changes users
will notice under `[Unreleased]` in the [changelog](./CHANGELOG.md).
