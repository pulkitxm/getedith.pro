# `ed longhand off`

Pauses expansion. The keyboard event tap is removed and the typing buffer is
cleared until expansion is turned on again.

```
ed longhand off [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit the status JSON of [`ed longhand status`](./status.md). |

```
$ ed longhand off
expansion is paused
```

## Where to go next

- [`ed longhand on`](./on.md) to resume
- [`ed longhand`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
