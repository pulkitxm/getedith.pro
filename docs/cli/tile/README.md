# `ed tile`

`ed tile` is the command-line surface for the Window Tiling page under Mac Utilities. It tiles the front window into halves, thirds, quarters and zones, centers or maximizes it, moves it between displays, arranges every window on a display at once, saves and restores workspaces, and manages app rules that place new windows as they open.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed tile window`](./window.md) | Runs one action on the front window. `ed tile left` is short for `ed tile window left`. |
| [`ed tile actions`](./actions.md) | Lists every action, what it does and its shortcut. |
| [`ed tile status`](./status.md) | Reports whether Accessibility is allowed, drag snapping, the gap and margin, the displays and their layouts. |
| [`ed tile zone`](./zone.md) | Moves the front window into a numbered zone of a zone layout. |
| [`ed tile layouts`](./layouts.md) | Lists zone layouts, or picks the layout for every display or one display. |
| [`ed tile arrange`](./arrange.md) | Tiles every window on the front display at once. |
| [`ed tile picker`](./picker.md) | Opens the layout picker for the front window. |
| [`ed tile workspace`](./workspace.md) | Lists, saves, restores and deletes workspaces. |
| [`ed tile rules`](./rules.md) | Lists, adds and removes app rules for new windows. |

Window Tiling needs Accessibility: it moves and resizes windows through it and reads only their positions, sizes and titles. Tiling respects the menu bar, the Dock and the notch, and keeps the gap and margin from the tool's settings between windows and at the screen edges. Apps in the excluded list are never tiled, arranged, saved or restored.
