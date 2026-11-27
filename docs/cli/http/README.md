# `ed http`

`ed http` is the command-line surface for the Requests page under Developer. It lists the saved collections, sends one request or a whole collection, prints a request as a curl command and saves a curl command as a request.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed http ls`](./ls.md) | Lists collections, their requests and the environments. |
| [`ed http send`](./send.md) | Sends one saved request and prints the response. |
| [`ed http run`](./run.md) | Sends every request in a collection and checks its tests. |
| [`ed http curl`](./curl.md) | Prints a saved request as a curl command without sending it. |
| [`ed http import-curl`](./import-curl.md) | Saves a curl command from a file as a request. |

Collections and environments are JSON files in the Requests data folder. `{{variables}}` are filled from the active environment, or the one named by `--env`. Secret variables are read from the Keychain when a request is sent and never appear in output or history. Only `send` and `run` use the network.
