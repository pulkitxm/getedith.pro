# `ed crew activity`

`ed crew activity status` reads the coding sessions and permission requests
Crew observed through the provider hooks turned on in Crew's Agent activity
settings.

```
ed crew activity status [--json]
```

The table shows each session's provider, identifier, state, and current tool.
It also prints the number of pending approvals. JSON includes the complete
activity snapshot, including sessions and approval requests.

The hooks Crew installs run `ed crew activity hook`, so Crew receives its own
events and the original Agents extension keeps receiving its own through
`ed agent activity`. Both can be on at once.

This command does not enable integrations or approve requests. Configure
providers in Crew's Agent activity settings and make permission decisions in
the app. The command exits 4 when Crew is unavailable.

## Where to go next

- [`ed crew integrations`](./integrations.md), the hooks that report state to the engine
- [`ed crew`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
