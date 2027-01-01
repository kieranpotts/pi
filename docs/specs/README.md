# 📋 Requirements specification

This specification describes the harness at this revision. Start with the
[context](./context/README.md) to see when these requirements apply.

## Behaviors

- [B1 — Select extensions to install](./behaviors/B1.md)
- [B2 — Switch roles during a conversation](./behaviors/B2.md)
- [B3 — Review tool calls](./behaviors/B3.md)
- [B4 — Run a single program](./behaviors/B4.md)
- [B5 — Search the web and fetch pages](./behaviors/B5.md)
- [B6 — Vary the working message](./behaviors/B6.md)

## Qualities

- [Q1 — Preserve user roles](./qualities/Q1.md)
- [Q2 — Require explicit approval for flagged tool calls](./qualities/Q2.md)

----

## Maintaining the specification

Update the affected files alongside the implementation. Record what users
and models can observe, including what happens when an operation fails.

Give each new behavior or quality the next unused ID in its category and a file
named after that ID, eg. `behaviors/B7.md`. Link it above. Keep IDs stable so
plans and decisions can refer to them.

See the [contributing guidelines](../../CONTRIBUTING.md) for how to propose
a change.
