# `ed longhand on`

Resumes expansion: Longhand starts watching typed keywords and keeps doing so
across launches until you turn it off. The keyboard event tap is created only
once Input Monitoring and Accessibility are both allowed, and it only listens.

```
ed longhand on [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit the status JSON of [`ed longhand status`](./status.md). |

```
$ ed longhand on
Allow Input Monitoring for Edith so Longhand can notice keywords as you type.
```

## Where to go next

- [`ed longhand off`](./off.md) to pause again
- [`ed longhand`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
