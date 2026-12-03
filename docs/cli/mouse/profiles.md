# `ed mouse profiles`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse profiles [--json]
```

Lists every device profile with its id and what it changes. JSON output is an array of profiles with `id`, `name`, `vendorID`, `productID`, `ignore`, `smoothScroll`, `scrollSpeed`, `linearScroll`, `linesPerNotch`, `verticalDirection`, `horizontalDirection` and `buttons`; a `null` value follows the main settings. Does not change anything.
