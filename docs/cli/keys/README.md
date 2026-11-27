# `ed keys`

`ed keys` is the command-line surface for the Hyper Key page under Mac Utilities. It turns Caps Lock into Hyper, lists and changes Hyper shortcuts, and turns everything off again.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed keys status`](./status.md) | Reports whether Hyper Key is on, what Caps Lock does, the permission state, shortcuts and remaps. |
| [`ed keys bindings`](./bindings.md) | Lists every Hyper shortcut. |
| [`ed keys bind`](./bind.md) | Gives Hyper and a key a shortcut that opens an app, a link, a folder or an `ed` command. |
| [`ed keys unbind`](./unbind.md) | Removes the shortcut on a key. |
| [`ed keys on`](./on.md) | Turns Caps Lock into Hyper and starts shortcuts and remaps. |
| [`ed keys off`](./off.md) | Puts Caps Lock and every remapped key back. |

Caps Lock is remapped with the public `hidutil` key mapping, which macOS clears at logout; Edith applies it again when it starts and after the Mac wakes, and restores the mapping that was there before when Hyper Key is turned off, when Edith quits and when the extension is removed. Hyper Key needs Accessibility and Input Monitoring; without them Caps Lock keeps working as before. Press Left Shift, Right Shift and Escape together to turn everything off from the keyboard. Remaps are managed on the Hyper Key page.
