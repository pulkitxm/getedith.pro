# `ed audio-devices favorite`

[`ed audio-devices`](./README.md)

Adds an output to the favorites the switcher cycles, at the end of the order, or
removes it with `--remove`. Use `audioDevices.favorites` through
[`ed invoke`](../invoke/README.md) to set the whole order at once.

```
ed audio-devices favorite <device> [--remove] [--json]
```

| Argument or option | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<device>` | id or name | required | An output. |
| `--remove` | flag | off | Remove it from favorites. |
| `--json` | flag | off | Emit the status object on stdout. |

```
$ ed audio-devices favorite "Synthetic Display"
favorites: Synthetic Speakers, Synthetic Display
```

## Where to go next

- [`ed audio-devices next`](./next.md)
- [All `ed audio-devices` commands](./README.md)
- [All `ed` commands](../README.md)
