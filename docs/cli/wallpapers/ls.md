# `ed wallpapers ls`

[`ed wallpapers`](./README.md)

[The `ed` command line](../README.md)

```bash
ed wallpapers ls [--json]
```

Lists the scenes with their ids, names, groups and colour presets, and marks the one on the desktop. Does not change anything. JSON output is an array of objects with `id`, `name`, `category` (`sky`, `nature`, `abstract`, `geometric`, `retro` or `cozy`), `summary`, `applied` and `presets` (each with `id`, `name` and four `colors`).
