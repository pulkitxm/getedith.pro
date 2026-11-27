# `ed tile`

`ed tile` is the command-line surface for the Window Tiling page under Mac Utilities. It tiles the front window into halves, thirds and quarters, centers or maximizes it, moves it between displays, and lists every action with its keyboard shortcut.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed tile window`](./window.md) | Runs one action on the front window. `ed tile left` is short for `ed tile window left`. |
| [`ed tile actions`](./actions.md) | Lists every action, what it does and its shortcut. |
| [`ed tile status`](./status.md) | Reports whether Accessibility is allowed, drag snapping, the gap and the displays. |

Window Tiling needs Accessibility: it moves and resizes windows through it and reads only their positions and sizes. Tiling respects the menu bar, the Dock and the notch, and keeps the gap from the tool's settings around and between windows. Apps in the excluded list are never tiled.
