# `ed attention breaks status`

Shows whether screen breaks are on, active time toward the next break, what is
holding the nudge and today's outcomes.

```
ed attention breaks status [--json]
```

JSON has `enabled`, `phase` (`working`, `due` or `resting`), `hold` (`presenter`,
`focus`, `paused`, `idle`, `away` or `null`), `activeSeconds`,
`nextBreakInSeconds`, `nudged`, `snoozedUntil`, `snoozesLeft`, `restingUntil`,
`pausedUntil`, `settings` and `today`. `today` counts `taken`, `skipped`,
`missed`, `snoozed` and `rested` outcomes since midnight.

## Where to go next

- [`ed attention`](../README.md)
- [`ed attention breaks`](./README.md)
- [`ed attention breaks history`](./history.md)
