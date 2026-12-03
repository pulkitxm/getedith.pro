# `ed audio-devices next`

[`ed audio-devices`](./README.md)

Switches to the next connected favorite output, in the saved order, and wraps
around. Without favorites it cycles every output by name. It is the same as the
Next output shortcut (Control Option Command O by default), which also shows the
overlay unless `audioDevicesShowHUD` is off.

```
ed audio-devices next [--json]
```

| Option | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit the status object on stdout. |

```
$ ed audio-devices next
now using Synthetic Headphones
```

With no output connected it exits 4.

## Where to go next

- [`ed audio-devices favorite`](./favorite.md)
- [All `ed audio-devices` commands](./README.md)
- [All `ed` commands](../README.md)
