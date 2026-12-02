# `ed crew gather`

Gathers every open agent tab into one tab.

[`ed crew`](./README.md)

```
ed crew gather [--tab <tab>] [--json]
```

This is Gather All Tabs. Four or more agents land in a grid. Fewer land in columns.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | selected tab | Tab that receives every agent |
| `--json` | flag | off | Emit the layout as JSON |

## Examples

```
ed crew gather --tab 1
ed crew gather --json
```

## Where to go next

- [`ed crew separate`](./separate.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
