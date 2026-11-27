# `ed screen-saver ls`

[`ed screen-saver`](./README.md)

[The `ed` command line](../README.md)

```bash
ed screen-saver ls [--json]
```

Lists the eight scenes drawn for Edith: Flip Clock, Word Clock, Quiet Dial, Colour Drift, Starfield, Night Rain, Photo Drift and Desk Board. JSON output is an array with `id`, `name`, `kind` (`clock`, `ambient`, `photos` or `board`), `summary`, `redrawSeconds` (how often the scene draws at most) and `current`.
