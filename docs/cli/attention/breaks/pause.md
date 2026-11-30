# `ed attention breaks pause`

Stops counting active time and holds nudges for a while. Active time already
counted is kept.

```
ed attention breaks pause [--for <duration>] [--json]
```

The length defaults to `1h` and accepts up to `24h`. Exits with status 4 when
screen breaks are off. Output matches [`status`](./status.md).

## Where to go next

- [`ed attention`](../README.md)
- [`ed attention breaks`](./README.md)
- [`ed attention breaks resume`](./resume.md)
