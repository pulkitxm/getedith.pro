# `ed shelf share`

Asks the running Shelf to open its anchored macOS share picker for one or
more numbered items.

```text
ed shelf share <n...> [--json]
```

JSON reports `action`, `opened`, and an `items` array containing the full
item documents. Edith receives the whole selection at once,
then confirms that the picker opened before the command exits successfully.
Exit 4 means the Shelf extension is off, the items
are no longer available, or no shelf panel can present the picker.

- [`ed shelf`](./README.md)
- [All command groups](../README.md)
