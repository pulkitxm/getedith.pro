# `ed crew select`

Shows one Agents tab in the Edith window, the same way Command-number does.

[`ed crew`](./README.md)

```
ed crew select --tab <tab> [--json]
```

The board is tab 0. Hidden tabs keep their terminals, so selecting a tab does
not restart or replay anything.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | required | Tab to show |
| `--json` | flag | off | Emit the layout as JSON |

## Examples

```
ed crew select --tab 2
ed crew select --tab 0 --json
```

## Where to go next

- [`ed crew layout`](./layout.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
