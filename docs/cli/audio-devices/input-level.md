# `ed audio-devices input-level`

[`ed audio-devices`](./README.md)

Sets the level of the microphone in use, as a percentage. Some microphones,
including many USB and Bluetooth ones, do not let macOS change their level; for
those the command exits 4.

```
ed audio-devices input-level <percent> [--json]
```

| Argument or option | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<percent>` | 0 to 100 | required | The new level. |
| `--json` | flag | off | Emit the status object on stdout. |

```
$ ed audio-devices input-level 70
Synthetic Microphone input level 70%
```

## Where to go next

- [`ed audio-devices use`](./use.md)
- [All `ed audio-devices` commands](./README.md)
- [All `ed` commands](../README.md)
