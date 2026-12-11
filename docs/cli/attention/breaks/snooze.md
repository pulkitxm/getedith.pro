# `ed attention breaks snooze`

Snoozes the due break and withdraws its nudge. The nudge returns when the snooze
ends.

```
ed attention breaks snooze [--for <duration>] [--json]
```

The length defaults to the snooze setting and accepts `1m` to `1h`. Exits with
status 4 when screen breaks are off, no break is due or the break already used
its snooze limit. `postpone` is an alias. Output matches [`status`](./status.md).

## Where to go next

- [`ed attention`](../README.md)
- [`ed attention breaks`](./README.md)
- [`ed attention breaks on`](./on.md)
