# `ed attention breaks history`

Lists break outcomes recorded on this Mac, newest first, with totals.

```
ed attention breaks history [--range <range>] [--json]
```

The range defaults to `today` and accepts the same values as
[`ed attention summary`](../summary.md). Outcomes are `taken`, `skipped`,
`missed` (a nudge left unanswered), `snoozed` and `rested` (you stepped away
while a break was due). JSON has `from`, `to`, `totals` and `outcomes`, each
outcome with `kind`, `at` and `activeSeconds`.

## Where to go next

- [`ed attention`](../README.md)
- [`ed attention breaks`](./README.md)
- [`ed attention breaks status`](./status.md)
