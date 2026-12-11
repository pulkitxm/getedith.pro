# `ed pet pick`

[`ed pet`](./README.md)

[The `ed` command line](../README.md)

```bash
ed pet pick ID [--colour COLOUR] [--json]
```

Picks a pet by id or name from `ed pet ls`, with its first colourway unless `--colour` names another. Turns the pet on if it was off. An unknown pet exits with a not found error and an unknown colourway with a usage error.
