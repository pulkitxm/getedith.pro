# `ed scratchpad ls`

[`ed scratchpad`](./README.md)

[The `ed` command line](../README.md)

```bash
ed scratchpad [ls] [--json]
```

Lists notes in tab order, pinned notes first. Each line shows the position, `pinned` for pinned notes, the title and the id. A tab shows its name, or the first line of its note when it has none. JSON output reports `notes` (each with `id`, `position`, `title`, `named`, `pinned`, `preview`, `characters`, `words`, `revision`, `createdAt` and `updatedAt`), `selected` and `undo`, the title of the note `ed scratchpad undo` restores.
