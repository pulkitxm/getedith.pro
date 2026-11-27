# `ed menu-bar-styles apply`

[`ed menu-bar-styles`](./README.md)

[The `ed` command line](../README.md)

```bash
ed menu-bar-styles apply ID [--json]
```

Puts a style behind the menu bar on every display that is not turned off and remembers it, so it comes back when Edith launches. The colour, light or dark look and shape choices in Menu Bar Styles settings apply to it. An unknown style exits with an error that names `ed menu-bar-styles ls`, and on macOS older than 26 the command exits with an unavailable error.
