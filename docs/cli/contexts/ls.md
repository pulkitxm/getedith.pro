# `ed contexts ls`

[`ed contexts`](./README.md)

[The `ed` command line](../README.md)

```bash
ed contexts ls [--json]
```

Lists the current context of every tool: Kubernetes context and namespace, AWS profile and region, Google Cloud configuration and project, Azure subscription, Docker context, Terraform workspace, Node and Python defaults and Git identity. `ed contexts` and `ed contexts list` do the same. Values are read from each tool's own config files; tokens, keys and credentials are never read or printed. JSON output has `contexts` (each with `tool`, `title`, `found`, `current`, `facts`, `options`, `guarded`, `source`, `note` and `switch`), `guards`, `guarded`, `lastSwitch` and `backgroundTesting`. Does not change anything.
