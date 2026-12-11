# `ed app info`

Shows the identity of the installed Edith application.

```
ed app info [--json]
```

The plain form prints `name`, `version`, `build`, `bundle id`, and `bundle path`.
It reads the app this `ed` belongs to, or `/Applications/Edith.app`. It needs no
running app.

`--json` emits one object with `name`, `version`, `build`, `bundleID`,
`bundlePath`, and `creatorURL`.

## Where to go next

- [`ed app`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
