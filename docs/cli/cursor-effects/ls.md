# `ed cursor-effects ls`

[`ed cursor-effects`](./README.md)

[The `ed` command line](../README.md)

```bash
ed cursor-effects ls [--json]
```

Lists the eight trail styles and three click effects. `ed cursor-effects list` is an alias. Does not change anything. JSON output is an object with `trails` (each with `id`, `name`, `summary`, `tags`, `palette` and `active`) and `clicks` (each with `id`, `name`, `summary` and `active`). `active` is true only while effects are on.
