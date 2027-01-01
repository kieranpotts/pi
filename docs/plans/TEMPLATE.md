# Plan title, eg. "Install bundled roles with role-switcher"

- **Authors** — Your Name [@your-github-handle], ...
- **Created** — YYYY-MM-DD
- **Last updated** — YYYY-MM-DD
- **Plan PR** — #...

## Status

DRAFT | IN PROGRESS | DONE | ABANDONED

## References

Link to the relevant PRD, requirements, or ADRs. For example, a plan to
update the installer could link to `docs/specs/qualities/Q1.md` to explain
which user files to preserve.

## Approach

Explain the order of work and any constraints on what can ship together.

## Task breakdown

Keep task IDs stable. Link each task to its issue or pull request.

| ID  | Task                                         | Tracker | Depends on |
| --- | -------------------------------------------- | ------- | ---------- |
| T01 | Define when to install bundled roles         | #NN     | —          |
| T02 | Update the installer to preserve user roles  | #NN     | T01        |
| T03 | Document how role updates work               | #NN     | T01        |
| T04 | Verify fresh installs and updates            | #NN     | T02, T03   |

## Verification

How will you check the result? For installer changes, cover both a fresh
installation and an update to an existing Pi setup.

## Open questions (optional)

Which decisions could change the sequence or scope of the work?
