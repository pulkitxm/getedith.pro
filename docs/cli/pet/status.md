# `ed pet status`

[`ed pet`](./README.md)

[The `ed` command line](../README.md)

```bash
ed pet status [--json]
```

Reports which pet is out, its mood, what it is reacting to and whether it is moving or holding still and why. Does not change anything. JSON output reports `active`, `character`, `colour`, `mood`, `reason`, `line`, `source`, `agentWaiting`, `moving`, `restReason`, `side`, `placement`, `notch`, `displayed` and `reactions`, where each reaction has `id`, `enabled`, `live` and a `note` such as a missing provider.
