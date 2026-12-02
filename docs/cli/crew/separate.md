# `ed crew separate`

Turns one split tab into a tab per agent.

[`ed crew`](./README.md)

```
ed crew separate [--tab <tab>] [--json]
```

This is Separate Into Tabs. A tab with one agent is left as it is and the command fails.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--tab <tab>` | index, id, or title | selected tab | Split tab to separate |
| `--json` | flag | off | Emit the layout as JSON |

## Examples

```
ed crew separate --tab 1
ed crew separate --json
```

## Where to go next

- [`ed crew gather`](./gather.md)
- [`ed crew`](./README.md)
- [All `ed` commands](../README.md)
