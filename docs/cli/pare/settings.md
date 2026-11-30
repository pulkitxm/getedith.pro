# `ed pare settings`

Shows the settings the Pare page, the Home card and later commands use. They are
the same settings as in Pare settings. Until you choose a folder, copies go to an `Optimized` folder in
Pare's own data folder.

Usage:

```
ed pare settings [--json]
```

Options:

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Prints `lossy`, `jpegQuality`, `pngQuality`, `dither`, `effort`, `stripMetadata`, `keepColorProfiles`, `formats`, `output`, `folder` and `keepDates`. |

```
$ ed pare settings
Mode: Lossless
Effort: Balanced
Metadata: Removed
Color profiles: Kept
Formats: PNG, JPEG, GIF, SVG
Copies: /Users/you/Pictures/Optimized
Original dates: Not kept
```

## Where to go next

- [`ed pare set`](./set.md), to change them
- [`ed pare`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
