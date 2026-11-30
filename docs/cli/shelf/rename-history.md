# `ed shelf rename-history`

List completed, rolled back, and undone rename records, newest first.

```sh
ed shelf rename-history [--json]
```

Reads local records and recovers any interrupted operation before listing.
Text output contains the record UUID, state, and file count. JSON returns an
array of records with the same shape as `rename`. Preview-only records are
excluded, and a record that cannot be read is skipped rather than failing the
listing. Records persist across app restarts.

History keeps the newest 50 finished records. Previews that were never applied
are deleted after a day. Shelf expiry or removal can make an older record
impossible to undo.

- [`ed shelf`](./README.md)
- [`ed shelf rename-undo`](./rename-undo.md)
- [CLI index](../README.md)
