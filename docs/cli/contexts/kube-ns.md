# `ed contexts kube ns`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts kube ns NAMESPACE [--yes] [--json]
```

Previews setting the namespace of the current Kubernetes context, or sets it with `--yes`. The name must be a valid Kubernetes namespace name (lowercase letters, digits and dashes, at most 63 characters), or the command exits with a usage error. Uses kubectl when it is installed and otherwise edits only that context's `namespace` line.
