# `ed contexts kube use`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts kube use CONTEXT [--yes] [--json]
```

Previews switching the current Kubernetes context, or switches it with `--yes`. The context must be listed in the kubeconfig (`KUBECONFIG` or `~/.kube/config`). Edith runs `kubectl config use-context` when kubectl is installed and otherwise rewrites only the `current-context` line. A context that matches a guard pattern is flagged with `guarded`. JSON output reports `action`, `targets`, `applied`, `changed`, `from`, `to` and, once applied, `context`.
