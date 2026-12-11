# `ed http send`

[`ed http`](./README.md)

[The `ed` command line](../README.md)

```bash
ed http send COLLECTION/REQUEST [--env NAME] [--json]
```

Sends one saved request and prints the status line, time, size and body, with JSON bodies pretty printed, followed by the result of each test. Variables come from the active environment unless `--env` names another one; `--env none` sends without variables. JSON output reports `method`, `url`, `ok`, `passed`, `assertions`, and for a response `status`, `durationMs`, `size`, `truncated`, `headers` and `body`, or `bodyBase64` when the body is not text. The URL and history show secret values masked. An unknown request or environment exits with a not found error, and a request that gets no response exits non-zero with `error`.
