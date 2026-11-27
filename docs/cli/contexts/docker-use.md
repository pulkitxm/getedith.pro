# `ed contexts docker use`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts docker use CONTEXT [--yes] [--json]
```

Previews switching the current Docker context, or switches it with `--yes` by running `docker context use`. The Docker config also holds registry logins, so Edith never edits it directly: without the docker command line tool the command exits with an unavailable error.
