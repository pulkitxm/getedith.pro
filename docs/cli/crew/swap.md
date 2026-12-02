# `ed crew swap`

Swaps two agents that already share a tab.

[`ed crew`](./README.md)

```
ed crew swap <agent> <agent> [--json]
```

## Arguments

| Name | What it is |
| --- | --- |
| `<agent>` | Agent id, pane id, or unique title |
| `<agent>` | The other agent in the same tab |

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit the layout as JSON |

## Examples

```
ed crew swap w3:p1 w3:p2
ed crew swap w3:p1 w3:p2 --json
```

## Where to go next

- [`ed crew split`](./split.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
