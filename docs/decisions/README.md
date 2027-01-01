# 📜 Architecture decision records

Each architecture decision record (ADR) explains a significant design choice
and its alternatives. This permanent, append-only archive includes rejected
proposals. Link to the relevant PRD or requirement for the intended outcome.
Focus the ADR on the technical choice and its consequences.

## Structure

Give each decision its own directory and assign the next number in sequence.

```plaintext
decisions/
├── TEMPLATE.md         # The starting point for a new record.
└── 0001/               # One decision.
    ├── README.md       # The decision record itself.
    └── …               # Diagrams and other materials referenced from the README.
```

An ADR's index number is unique and permanent.

## Lifecycle

```plaintext
PROPOSED ──> ACCEPTED ──> SUPERSEDED
    │
    └──────> REJECTED
```

Start a record as `PROPOSED` and review it in a pull request. Merge it once
its status is `ACCEPTED` or `REJECTED`.

To revisit a decision, write a new record. Merged records are immutable
with one exception. When a new decision supersedes an old one, change the
old record's status to `SUPERSEDED` and link to its replacement.

## Index

- [0001 Install each extension as a self-contained directory](./0001/README.md)
- [0002 Run the TypeScript source directly](./0002/README.md)
- [0003 No versioned releases](./0003/README.md)
- [0004 Limit this repository to at-keyboard use](./0004/README.md)
- [0005 Confirm mutating and sensitive tool calls](./0005/README.md)
- [0006 Define roles as Markdown files that replace the system prompt](./0006/README.md)
- [0007 Apply a role's settings once, on selection](./0007/README.md)
- [0008 Replace `bash` with a shell-free command runner](./0008/README.md)
- [0009 Version the extensions as a bundle](./0009/README.md)
- [0010 Let Pi build the system prompt for a role](./0010/README.md)
- [0011 Keep tool selection out of roles](./0011/README.md)
- [0012 Let skills suggest a role](./0012/README.md)
- [0013 Replace the third-party web tools with a minimal local extension](./0013/README.md)
- [0014 Extend the project to the whole agent harness](./0014/README.md)
