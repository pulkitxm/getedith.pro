# `ed longhand ls`

Lists every Bifrost snippet that has a keyword, which is every snippet Longhand
expands. Snippets that ask for fields open Bifrost's form when their keyword is
typed. Nothing is changed.

```
ed longhand ls [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit a JSON array of `id`, `keyword`, `name`, `preview` and `asksForInput`. |

```
$ ed longhand ls
;sig  Signature
:date  Today's date
```

## Where to go next

- [`ed bifrost`](../bifrost/README.md) to add or edit snippets
- [`ed longhand`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
