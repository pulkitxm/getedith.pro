# `ed lid-awake battery`

Sets the battery floor: the percentage below which an active Lid Awake session
pauses while the Mac runs on battery. The floor is always on. It defaults to 20
percent and cannot go below 10 percent.

```
ed lid-awake battery <threshold> [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<threshold>` | integer `10` through `100` | required | Set the battery floor. |
| `--json` | flag | off | Emit the stored threshold as JSON. |

A number outside 10 through 100, a fraction or other text exits 1 without
changing the stored value.

```
ed lid-awake battery 20
ed lid-awake battery 30 --json
```

Human output is `battery floor = 20%`. JSON contains only the stored integer:

```json
{
  "batteryThreshold": 20
}
```

This is a preference write, and a running Edith picks it up at once. It does not start or stop Lid Awake by
itself. While running on battery, the engine pauses below the threshold and
retains `requestedActive: true`; after AC power is connected and the battery is
at least five percentage points above the threshold, it resumes. Starting Lid
Awake on battery below the floor is refused until the Mac is plugged in.

## Where to go next

- [`ed lid-awake`](./README.md), the rest of this group
- [`ed lid-awake status`](./status.md), see the current pause state
- [`ed config get lidAwakeBatteryThreshold`](../config/get.md), read the same preference
- [All `ed` commands](../README.md)
