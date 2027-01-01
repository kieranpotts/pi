# 💡 Product ideas

What to build next, and why. Each idea worth pursuing is written up as a product
requirements document (PRD), with enough detail to decide whether to go ahead.

This is a permanent archive of every PRD, including those that were ultimately
rejected, so that future readers can see why an idea was turned down.

A PRD describes a need — a problem, the desired outcome, the scope, and the
proposed requirements. Technical decisions belong in the [ADRs](../decisions/).

## Structure

Copy [the template](./TEMPLATE.md) to `docs/ideas/<slug>/README.md` and add
the PRD to the index below. Keep its status in the index up to date.

```plaintext
ideas/
├── TEMPLATE.md       # The starting point for a new PRD.
└── <slug>/           # One PRD.
    ├── README.md     # The PRD itself.
    └── …             # Research, sketches, or other supporting artifacts.
```

The slug is the PRD's permanent identity.

## Lifecycle

```plaintext
DRAFT ──> PROPOSED ──> ACCEPTED ──> SUPERSEDED
              │
              └──────> REJECTED
```

Record an idea as a `DRAFT` at any time, even if some questions are still open.
Change it to `PROPOSED` when it is ready for a decision. `ACCEPTED` means the
idea is worth building. It does not mean that the work is scheduled or released.

Once a PRD is `ACCEPTED` or `REJECTED`, the document is immutable. Only the
value of its `Status` field may later be changed to `SUPERSEDED`, with a pointer
added to the newer PRD that replaces it.

To change what was agreed, or to revisit a rejected idea, write a new PRD. Do
not edit an old one.

## Index

- [Gate PowerShell commands](./gate-powershell-commands/README.md) — `DRAFT`
