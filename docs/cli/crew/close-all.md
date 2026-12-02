# `ed crew close-all`

Closes every agent tab after a preview.

[`ed crew`](./README.md)

```
ed crew close-all [--yes] [--json]
```

The board stays open. Without `--yes` nothing changes.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--yes` | flag | off | Close the tabs after the preview |
| `--json` | flag | off | Emit the plan, or the layout, as JSON |

## Examples

```
ed crew close-all
ed crew close-all --yes
```

## Where to go next

- [`ed crew close-tab`](./close-tab.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
