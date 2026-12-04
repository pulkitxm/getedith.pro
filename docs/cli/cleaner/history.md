# `ed cleaner history`

List receipts for everything Cleaner removed, with identifiers, original paths and how each was removed: `trash` (moved to the Trash and restorable), `deleted` (deleted permanently) or `worktree` (removed with `git worktree remove`).

```sh
ed cleaner history
ed cleaner history --json
```

Cleaner retains at most 500 receipts. The app offers path search and pages of 50 receipts. A receipt does not guarantee the item still exists in Trash. Emptying Trash or changing an item may prevent restoration.

Use the identifier of a `trash` receipt with [`restore`](./restore.md); `deleted` and `worktree` receipts are a record only and cannot be restored.

[Back to Cleaner](./README.md).

[All commands](../README.md).
