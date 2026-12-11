# Terminal

[CLI reference](../README.md)

Terminal has no `ed terminal` command. Its operations are sent with
[`ed invoke`](../invoke/README.md) to the running extension.

| Workflow | Reference |
| --- | --- |
| Wrap a command and keep its result | [`ed run` and `ed runs`](../run-inbox.md) |
| Review, render, cancel, save or discard a VHS tape | [Terminal demo export](./demo.md) |

Open a project folder in a new tab with the shell and settings you chose:

```sh
ed invoke terminal terminal.openProject --json '{"path":"/Users/me/Projects/app"}'
```

The payload accepts only an absolute `path` to an existing folder. No command is
typed into the new tab.
