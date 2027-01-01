# 🗺️ Delivery plans

Use a delivery plan when the order of work needs explaining.

## Structure

Copy [the plan template](./TEMPLATE.md) to `docs/plans/<slug>/README.md`.
Link to the PRD, requirements, or ADRs that explain the work. Track task
status in the linked issues or pull requests.

```plaintext
plans/
├── TEMPLATE.md       # The starting point for a new plan.
└── <slug>/           # One plan.
    ├── README.md     # The plan itself.
    └── …             # Supporting files, eg. session transcripts.
```

The slug is the plan's permanent identity.

## Lifecycle

```plaintext
DRAFT ──> IN PROGRESS ──> DONE
  │            │
  └────────────┴────────> ABANDONED
```

A plan is a mutable working document while it is open, and becomes immutable
once it is done or abandoned.

Keep the task table current as dependencies change. Add a diagram only if
it makes the sequence easier to follow.
