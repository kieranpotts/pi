# 🔬 Research reports

These are cited, point-in-time answers to questions that were blocking a
decision, and that the project's own code and documentation couldn't settle. A
report might establish how a library behaves, what a regulation requires, or how
others have solved a similar problem.

A report supplies evidence. It does not make the decision. Technical decisions
belong in the [ADRs](../decisions/), which should link to the research that
informed them.

## Structure

One directory per report, dated by when the research was done.

```plaintext
research/
├── TEMPLATE.md         # The starting point for a new research report.
└── YYYY-MM-DD-<slug>/  # One report.
    ├── README.md       # The report itself.
    └── …               # Supporting artifacts referenced from the README.
```

## Evidence

- Cite only sources that you have read, and prefer primary sources.

- Mark each finding as sourced or inferred, and give the version or date that it
  holds for.

- Report disagreements between sources, and any questions left open. "The
  sources don't settle this" is a valid answer.

- Leave out secrets and personal data. Quote sources briefly, and link to them.

## Immutability

A report is a snapshot in time, and is immutable once merged. Findings go out of
date, so check the date before relying on one. Do not edit a merged report —
write a new one instead, and link back to the old one.
