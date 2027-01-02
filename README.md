# Harness [![CI check pipeline status][ci-badge]][ci-workflow]

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**Personal and experimental extensions for the [Pi coding agent][pi].**

I use these extensions when I'm at the keyboard working with Pi.

> [!IMPORTANT]
> This harness infrastructure is intended for coding agents that run in local
> development environments. It is not intended for use in cloud CI/CD
> environments, and it must not be used in production deployments.

> [!WARNING]
> I build these extensions for personal use. They may change, break, or
> disappear at any time. I don't offer support or guarantee stability.

## ☑️ Requirements

> [!TIP]
> I recommend running Pi in a devcontainer for better isolation from the host
> system. Pi runs with all the permissions of the user who starts it, including
> access to any files the user can read or change.

Install the [Pi coding agent][pi] where you plan to run it and
check that `pi` is on your `PATH`.

```sh
npm install -g @earendil-works/pi-coding-agent
```

## 🧭 Usage

Follow each extension's link for usage instructions and limitations.

- [`role-switcher`](./src/extensions/role-switcher/README.md) adds a `/role`
  menu for switching system prompts. Choose from eight roles or write your own
  in Markdown. Roles can also set the model and thinking level, and skills can
  suggest a role to switch to.

- [`tool-gate`](./src/extensions/tool-gate/README.md) prompts the user before
  making calls to dangerous built-in tools such as `write` and `edit`, or calls
  that name sensitive files in path arguments.

- [`command-gate`](./src/extensions/command-gate/README.md) replaces `bash`
  with a runner that executes one program at a time. It rejects shell control
  operators and asks before running non-allow-listed programs, or commands that
  name sensitive files.

- [`web-search`](./src/extensions/web-search/README.md) gives models
  `web_search` and `web_fetch` tools that search the web and fetch pages
  through the local Ollama server's experimental web API.

- [`pickling-penguins`](./src/extensions/pickling-penguins/README.md) replaces
  Pi's "Working..." status with random messages such as "Pickling penguins...".

## Installing and updating

From the repository root, run `make install` to install all five extensions.
The installer requires Bash. To select individual extensions to install, or to
pass other options, use `ARGS`.

| Command                                      | Effect                                       |
| -------------------------------------------- | -------------------------------------------- |
| `make install`                               | Install all available extensions.            |
| `make install ARGS=role-switcher`            | Install one extension and its bundled roles. |
| `make install ARGS="command-gate tool-gate"` | Install both gates.                          |
| `make install ARGS=--list`                   | List available extensions (`-l`).            |
| `make install ARGS=--help`                   | Show installer help (`-h`).                  |

If Make is unavailable, call `./run/install` directly. Pass names or options
after the script name, eg. `./run/install command-gate tool-gate`.

The installer replaces each selected extension directory under
`~/.pi/agent/extensions/`. To update an extension, pull the latest changes
from this repository and then simply re-run the installer. The
[changelog](./CHANGELOG.md) summarizes what has changed. Its version numbers
are only markers in the project's history, not stability guarantees.

The bundled roles for `role-switcher` are installed only if you have no roles in
`~/.pi/roles/`. Updating doesn't change your existing roles.

You can also copy an extension directory manually. There's no build step.

```sh
mkdir -p ~/.pi/agent/extensions
cp -R src/extensions/pickling-penguins ~/.pi/agent/extensions/
```

Pi loads new and updated extensions the next time it starts. To load them
in the current session, enter `/reload` into Pi's prompt.

## 📓 Developer documentation

See the [contributing guidelines](./CONTRIBUTING.md).

---

Copyright © 2020-present Kieran Potts, [MIT license](./LICENSE.txt)

[ci-badge]: https://github.com/kieranpotts/harness/actions/workflows/check.yaml/badge.svg
[ci-workflow]: https://github.com/kieranpotts/harness/actions/workflows/check.yaml
[pi]: https://pi.dev/
