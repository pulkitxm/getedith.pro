# `ed scratchpad search`

[`ed scratchpad`](./README.md)

[The `ed` command line](../README.md)

```bash
ed scratchpad search QUERY [--limit N] [--json]
```

Finds the notes that contain every word of `QUERY`, ignoring case and accents. A title that is the query ranks first, then a title that starts with it, then titles that contain the words, then notes that use the words often or at the start of a word. Pinned and recently edited notes win ties. `--limit` defaults to 20 and is capped at 200. JSON output reports `query` and `results`, each with `id`, `title`, `snippet`, `score`, `matches`, `pinned` and `updatedAt`.
