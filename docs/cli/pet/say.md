# `ed pet say`

[`ed pet`](./README.md)

[The `ed` command line](../README.md)

```bash
ed pet say MOOD [--json]
```

Plays one mood for a few seconds, then the pet goes back to reacting. Moods are `idle`, `busy`, `waiting`, `happy`, `sleepy`, `dancing` and `quiet`. Fails while the pet is off, and an unknown mood exits with a usage error.
