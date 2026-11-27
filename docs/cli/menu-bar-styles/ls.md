# `ed menu-bar-styles ls`

[`ed menu-bar-styles`](./README.md)

[The `ed` command line](../README.md)

```bash
ed menu-bar-styles ls [--json]
```

Lists the twelve styles with their ids, names and shapes, and marks the one that is on. Does not change anything. JSON output is an array of objects with `id`, `name`, `summary`, `shape` (`strip`, `island` or `split`), `radius`, `frosted`, `tintable`, `applied`, and `light` and `dark` looks (each with `colors`, `border`, `accent` and `ink`).
