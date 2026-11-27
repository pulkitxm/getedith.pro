# `ed http curl`

[`ed http`](./README.md)

[The `ed` command line](../README.md)

```bash
ed http curl COLLECTION/REQUEST [--env NAME] [--json]
```

Prints the saved request as a curl command and sends nothing. Variables from the environment are filled in, except secret ones, which stay as `{{name}}` so the command is safe to share. JSON output is an object with `curl`.
