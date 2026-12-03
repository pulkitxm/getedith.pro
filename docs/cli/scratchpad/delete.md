# `ed scratchpad delete`

[`ed scratchpad`](./README.md)

[The `ed` command line](../README.md)

```bash
ed scratchpad delete NOTE [--yes] [--json]
```

Without `--yes`, reports which note it would delete and changes nothing. With `--yes` it deletes the note. The last 20 deleted notes are kept so `ed scratchpad undo` or Undo on the page can restore them. JSON output reports `action`, `targets`, `id`, `applied`, `changed` and `undo`.
