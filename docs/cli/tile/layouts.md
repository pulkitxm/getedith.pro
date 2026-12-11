# `ed tile layouts`

[`ed tile`](./README.md)

[The `ed` command line](../README.md)

```bash
ed tile layouts [--json]
ed tile layouts LAYOUT [--display N] [--json]
```

Lists the built-in zone layouts (Halves, Thirds, Four corners, Six grid, Main and stack, Wide center) and the custom layouts drawn on the Zones tab, with the displays that use each one. Pass a layout id or name to make it the active layout for every display, or for one display with `--display`. Each display keeps its own layout; it is the one the layout picker shows and the one used when you hold Shift while dragging a window. JSON output lists `id`, `name`, `builtIn`, `zones` and `displays`.
