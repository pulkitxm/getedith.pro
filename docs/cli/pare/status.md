# `ed pare status`

Shows each image in the current or last batch with its sizes and result.

Usage:

```
ed pare status [--json]
```

Options:

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Prints `running`, `items`, `summary` and `ready`. |

Each item has `name`, `source`, `format`, `status`, `before`, `after`, `saved`,
`output`, `method`, `lossless` and `detail`. `status` is `queued`, `working`,
`optimized`, `unchanged`, `failed` or `cancelled`. `ready` lists the copies to
share: optimized copies, and the originals of images with no savings.

```
$ ed pare status
FILE       STATUS      BEFORE    AFTER      SAVED  METHOD
logo.png   Optimized   1.7 KB    938 bytes  43.5%  Lossless PNG
pixel.gif  No savings  54 bytes  54 bytes   -      -
Saved 721 bytes of 1.7 KB (42.1%)
```

## Where to go next

- [`ed pare optimize`](./optimize.md), to start a batch
- [`ed pare`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
