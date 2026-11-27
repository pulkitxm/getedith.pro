# `ed voice language`

[`ed voice`](./README.md)

[The `ed` command line](../README.md)

```bash
ed voice language [--json]
ed voice language ID [--download] [--json]
```

Without an id, lists the languages that can be recognized on this Mac and marks the one in use. JSON output has `selected`, `downloads` (whether this macOS lets Voice Type download languages) and `languages`, each with `id`, `name`, `installed` and `selected`.

With an id such as `en-GB`, recognizes that language from now on. An unknown id exits with a not found error. A language whose model is not on this Mac yet exits with an unavailable error unless `--download` is given, which downloads the model from Apple first. JSON output reports `action`, `changed` and `status`.
