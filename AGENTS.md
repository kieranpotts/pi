# Harness

Personal and experimental extensions for the [Pi coding agent](https://pi.dev).
Each extension uses Pi's TypeScript API to register tools, commands, or event
handlers.

`make install` copies each directory from `src/extensions/` to
`~/.pi/agent/extensions/`. There's no build step, because Pi runs the
TypeScript source directly.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **TypeScript** — Pi runs the source directly. Node.js uses native type
  stripping for tests. Type-check separately with `tsc --noEmit`.

- **Node.js 22.19+** for the tooling and the built-in test runner.

- **ESLint** with [**neostandard**](https://github.com/neostandard/neostandard)
  style rules.

- **Bash** for the `run/` scripts, with **ShellCheck** for static analysis.

- The **pre-commit** framework for commit validation.

## Project structure

- **`src/extensions/<name>/index.ts`** — An extension's entry point, with a
  default-exported factory `(pi: ExtensionAPI) => void`. Helper modules
  (eg. `messages.ts`) sit alongside th index and MUST BE imported with explicit
  `.ts` extensions (this is a requirement of Node's type-stripping).

- **`test/extensions/<name>/`** — Node.js tests (`*.test.ts`) mirror the
  `src/extensions/` layout. Keep tests outside `src/` to exclude them from
  installation.

- **`src/roles/<name>.md`** — Bundled roles for `role-switcher`. The installer
  copies these files to `~/.pi/roles/`, but only if that directory has no roles
  installed there already. Each body supplies the role's system prompt. Optional
  YAML front-matter sets the model and thinking level, which are automatically
  selected when the role is chosen. Keep these files outside `src/extensions/`
  so the installer doesn't also copy them into the extension directory.

- **`run/`** — Development scripts, which include `install`, `lint`, `fix`,
  `lint-shell`, `lint-editorconfig`, `format`, `typecheck`, `test`, `drift`,
  `check`, and `version`.

- **`tsconfig.json`** — TypeScript configuration for type-checking with
  `noEmit`, strict mode, NodeNext, and explicit `.ts` imports.

- **`run/inc/fn/`** — Shared shell helpers.

- **`run/inc/var/`** — Shared shell variables.

- **`eslint.config.js`** — Lint configuration. **`package.json`** defined some
  `npm` script aliases.

- **`.github/workflows/`** — Delivery pipeline configuration.

- **`CHANGELOG.md`** — High-level history of the extensions bundle. The version
  numbers are a convenience for tracking the project's evolution, and promise
  nothing about stability or support.

- **`docs/development/`** — Developer documentation.

- **`docs/style/`** — Style guide. Conventions that are unique to this project.

- **`docs/ideas/`** — Product requirements documents (PRDs) for new ideas.

- **`docs/specs/`** — Current context, behaviors, and qualities.

- **`docs/plans/`** — Delivery plans.

- **`docs/research/`** — Research reports.

- **`docs/decisions/`** — Architecture decision records (ADRs).

## Documentation

See [Choosing what to document](./CONTRIBUTING.md#choosing-what-to-document)
for when to use each document. Small changes can go straight to implementation.

- You MUST update an extension's `README.md` when its behavior changes.

- You SHOULD record changes that users of the extensions would notice under
  `[Unreleased]` in [`CHANGELOG.md`](./CHANGELOG.md). Leave out internal
  changes.

- [**ADRs**](./docs/decisions/README.md) record why the extensions are designed
  as they are. Read the relevant ones before you change the design of an
  existing extension or the installer. Write an ADR before building each new
  harness component, per [ADR 0014](./docs/decisions/0014/README.md).
  Merged ADRs MUST be treated as immutable,
  except for style edits and to change their status. To revisit a past decision,
  write a new ADR that supersedes the previous one.

- [**PRDs**](./docs/ideas/README.md) propose changes and explain why. They
  MUST NOT contain code or technical designs, which belong in ADRs. Add each new
  PRD to the index. A PRD MUST be treated as immutable once it is accepted or
  rejected, except to change its status.

- [**Requirements specification**](./docs/specs/README.md) describes current
  behavior and qualities. Update the affected files and index alongside the
  implementation.

- [**Research reports**](./docs/research/README.md) document external evidence
  for a decision. Use the report template and leave merged reports unchanged.
  To update findings, write a new report and link to the previous one.

- [**Delivery plans**](./docs/plans/README.md) are optional. Use them to
  sequence tasks. Track progress in the linked issues or pull requests.

- You MUST read the [**style guide**](./docs/style/README.md) before writing or
  reviewing code. It takes precedence over the technical standards listed under
  [References](#references).

- Read [**testing**](./docs/development/testing.md) for the checks.

- Follow
  [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
  for commit messages. The `validate-commit-message` hook and the
  `validate-commit-messages` workflow check the format.

## Tools

- **`make install`** — Install all extensions into `~/.pi/agent/extensions/`.
  Use `make install ARGS=--list` to see available extensions, or
  `make install ARGS="command-gate tool-gate"` to install selected ones.

- **`make lint`** — Lint with ESLint.

- **`make fix`** — Auto-fix lint problems with ESLint.

- **`make typecheck`** — Type-check with `tsc --noEmit`. Use
  `make typecheck ARGS=--watch` to check again when files change.

- **`make test`** — Run the test suite. Use `make test ARGS=--watch` to
  rerun tests when files change.

- **`make drift`** — Check that the installed version of Pi matches the version
  pinned in `package.json` (which is used in tests). Run this before tests, to
  ensure the tests validate behavior in the latest installed version of Pi.
  Skip where Pi is not installed, eg. in CI.

- **`make check`** — Run ESLint, ShellCheck, type-checking, tests, and the
  drift check in order. CI runs this, too.

- **`make format`** — Format Markdown files in place. To format selected
  files, use `make format ARGS="README.md SECURITY.md"`.

- **`make version`** — Tag a new version of the bundle. Interactive. Moves the
  `CHANGELOG.md` "Unreleased" entries under the new version, commits, and
  creates an annotated tag, without pushing. Agents MUST NOT run this unless
  the user asks for it.

- **`make lint-shell`** — Lint the `run/` shell scripts with ShellCheck.

- **`make lint-editorconfig`** — Check tracked files against `.editorconfig`.
  CI runs this in its own workflow, so `make check` leaves it out.

## Rules

- MUST author each extension as a directory `src/extensions/<name>/` with an
  `index.ts` entry point that default-exports a factory function
  `(pi: ExtensionAPI) => void`.

- MUST import Pi's types from `@earendil-works/pi-coding-agent`, and import
  local helper modules with their explicit `.ts` extension. Pi and Node both
  require the file extension.

- MUST open each extension's `index.ts` with a doc comment (`/** … */`) whose
  first paragraph is a short, user-facing summary of the extension. The
  installer discovers extensions from `src/extensions/`, and
  `./run/install --list` prints the opening paragraph as the extensions'
  description.

- MUST keep tests under `test/extensions/<name>/`, mirroring the
  `src/extensions/` layout, and never inside `src/` — because `make install`
  copies each extension directory verbatim and so would ship the tests.

- MUST NOT import from one extension into another. Each is installed on its own.
  If two extensions need the same code, duplicate it and test that the copies
  match. Write tests to catch drift in behavior between extensions with shared
  logic.

- MUST run `make format` and `make check` before committing. Both commands must
  pass. CI runs `check` on every push and pull request.

- SHOULD avoid `as never` and `as any` when registering tools and event
  handlers. If Pi expects a TypeBox `TSchema` but accepts plain JSON Schema
  at runtime, limit any necessary cast to that API call and explain why.
  Never use a cast to hide a type error in the surrounding logic.

- MUST keep the `run/` shell scripts strict (`set -euo pipefail`) and passing
  ShellCheck.

- SHOULD keep pure, testable logic in helper modules (eg. `messages.ts`) so it
  can be unit-tested without faking the `ExtensionAPI`.

- MUST hard-wrap Markdown at 80 columns, except for tables and long URLs.
  `make format` does this automatically.

- The root [`README`](./README.md) is for _users_ of the extensions. Material
  for developers and maintainers MUST NOT be included there — that belongs in
  [`docs/development/`](./docs/development/README.md), with the root-level
  [`CONTRIBUTING`](./CONTRIBUTING.md) file being the entry point.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores it.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-27: Markdown**](https://kieranpotts.com/standards/027/AGENTS.md)
- [**TS-32: Bash**](https://kieranpotts.com/standards/032/AGENTS.md)
- [**TS-36: ECMAScript (JavaScript/TypeScript)**](https://kieranpotts.com/standards/036/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
- [**TS-62: Make**](https://kieranpotts.com/standards/062/AGENTS.md)
