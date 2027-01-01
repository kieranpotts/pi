# Gate PowerShell commands

- **Authors** — Kieran Potts [@kieranpotts]
- **Created** — 2027-01-01
- **Last updated** — 2027-01-01
- **Decision date** — N/A
- **PR** — N/A

## Status

DRAFT

## Summary

Users who install `command-gate` should get the same protection for PowerShell
commands as they do for Bash commands.

## Motivation

On Windows, a model can use Pi's PowerShell tool to change files, read secrets,
or run programs without approval. Neither gate checks these commands.
[`command-gate` covers Bash](../../specs/behaviors/B4.md), and `tool-gate`
doesn't inspect commands.

Pi added the PowerShell tool in v0.84.3. The gap came to light when this
project moved from Pi v0.82.0 to v1.12.0.

## Scope

**In-scope** — PowerShell commands that a model runs with Pi's PowerShell tool,
including those it runs from `codemode` scripts.

**Out-of-scope**

- Pi on Linux, macOS, and WSL. The tool can be turned on there, but it refuses
  to run.

- Commands that the user types into Pi directly.

- Tools from other extensions and MCP servers that run commands.

- Protection from a determined attacker. The gates are safeguards for someone
  at the keyboard, not a security boundary.

## Requirements

1.  With `command-gate` installed, a PowerShell command from a model runs only
    if the gate allows it or the user approves it.
2.  If the check fails or the gate can't ask for a required approval, the
    command is refused.
3.  Approval prompts look and behave like those for Bash commands.
4.  Users who leave the PowerShell tool disabled see no change.

## Examples

- A model uses PowerShell to delete a folder. The user is asked first or the
  command is refused. If the user leaves the prompt unanswered for 60 seconds,
  the command doesn't run.
- A command the gate allows without approval runs straight away.
- A user types a command into Pi directly. It runs as it does today.
- A user on Linux updates `command-gate`. Bash commands are checked as before,
  and no PowerShell tool appears.

## Assumptions

- Some users of these extensions run Pi natively on Windows, with the PowerShell
  tool turned on. This is unconfirmed. If nobody does, a warning in the
  documentation may be enough.

- Users expect `command-gate` to cover every shell, not only Bash.

## Open questions

- Is anyone affected? For the maintainer. This blocks a decision.

- Should PowerShell commands be refused outright, always need approval, or be
  checked against an allow-list as Bash commands are? For the maintainer. This
  doesn't block a decision on whether to close the gap.

- Should the same allow-list apply to both shells? For the maintainer. This
  doesn't block a decision.

## Decision

Not yet decided.

## References

- [Pi on Windows](https://pi.dev/docs/latest/windows)
