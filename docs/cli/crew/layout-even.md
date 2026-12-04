# `ed crew layout even`

Gives every pane in a Crew tab the same share of the window.

[`ed crew`](./README.md)

```
ed crew layout even [--tab <tab>] [--json]
```

This is Even Out in the layout popover.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | selected tab | Which tab to even out |
| `--json` | flag | off | Emit the layout as JSON |

## Examples

```
ed crew layout even --tab 1
ed crew layout even --json
```

## Where to go next

- [`ed crew layout apply`](./layout-apply.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
