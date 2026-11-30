# `ed pare set`

Changes the saved settings. It takes the same options as
[`ed pare optimize`](./optimize.md) and prints the result as
[`ed pare settings`](./settings.md) does.

Usage:

```
ed pare set [options] [--json]
```

```
$ ed pare set --lossy --png-quality 70 --keep-dates
Mode: Lossy (JPEG 80, PNG 70)
Effort: Balanced
Metadata: Removed
Color profiles: Kept
Formats: PNG, JPEG, GIF, SVG
Copies: /Users/you/Pictures/Optimized
Original dates: Kept
```

## Where to go next

- [`ed pare settings`](./settings.md), to read them
- [`ed pare`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
