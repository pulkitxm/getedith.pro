# `ed crew close-right`

Closes Agents tabs to the right of one tab, after a preview.

[`ed crew`](./README.md)

```
ed crew close-right [--tab <tab>] [--yes] [--json]
```

Without `--yes` nothing changes.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | selected tab | Last tab that stays |
| `--yes` | flag | off | Close the tabs after the preview |
| `--json` | flag | off | Emit the plan, or the layout, as JSON |

## Examples

```
ed crew close-right --tab 1
ed crew close-right --yes
```

## Where to go next

- [`ed crew close-all`](./close-all.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
