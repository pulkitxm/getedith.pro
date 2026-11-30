# `ed shelf rename-undo`

Preview the reverse of a completed rename.

```sh
ed shelf rename-undo <record-uuid> [--json]
```

Use a UUID from `rename-history`. Each file must still have its expected name,
identity, size, and modification time. Missing or changed files block undo.
Occupied original names appear as collisions in the reverse preview. The
command saves a new plan without moving files.

Inspect the new plan and apply its UUID with `rename-apply --yes`. A completed
undo marks its original record `undone` and retains its own applied record.
An undo can itself be reversed while its files remain unchanged.

- [`ed shelf`](./README.md)
- [`ed shelf rename-apply`](./rename-apply.md)
- [CLI index](../README.md)
