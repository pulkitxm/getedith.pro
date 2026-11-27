# `ed contexts`

`ed contexts` is the command-line surface for the Contexts page under Developer. It shows which cloud, cluster and runtime your terminal commands will hit, switches Kubernetes, Docker and Google Cloud contexts after a preview, and manages the production guard patterns.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed contexts ls`](./ls.md) | Lists the current context of every tool, with guarded ones flagged. |
| [`ed contexts kube use`](./kube-use.md) | Previews or switches the Kubernetes context. |
| [`ed contexts kube ns`](./kube-ns.md) | Previews or sets the namespace of the current Kubernetes context. |
| [`ed contexts docker use`](./docker-use.md) | Previews or switches the Docker context. |
| [`ed contexts gcloud use`](./gcloud-use.md) | Previews or activates a Google Cloud configuration. |
| [`ed contexts aws export`](./aws-export.md) | Prints the export line that selects an AWS profile in a shell. |
| [`ed contexts guard ls`](./guard-ls.md) | Lists the production guard patterns. |
| [`ed contexts guard add`](./guard-add.md) | Previews or adds a guard pattern. |
| [`ed contexts guard rm`](./guard-rm.md) | Previews or removes a guard pattern. |

Every value is read from the tool's own config files and only names are shown: Edith never reads or prints tokens, keys or credentials, and never opens the AWS credentials file. Commands that change something preview until you pass `--yes`, and nothing is switched while Edith runs for background testing. `KUBECONFIG`, `AWS_PROFILE` and similar variables are read from your login shell settings, so a value changed inside one running shell is not seen.
