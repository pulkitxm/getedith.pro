# `ed crew close-others`

Closes every Agents tab except one, after a preview.

[`ed crew`](./README.md)

```
ed crew close-others [--tab <tab>] [--yes] [--json]
```

Passing the board closes every agent tab. Without `--yes` nothing changes.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | selected tab | Tab to keep |
| `--yes` | flag | off | Close the others after the preview |
| `--json` | flag | off | Emit the plan, or the layout, as JSON |

## Examples

```
ed crew close-others --tab 1
ed crew close-others --yes
```

## Where to go next

- [`ed crew close-tab`](./close-tab.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
