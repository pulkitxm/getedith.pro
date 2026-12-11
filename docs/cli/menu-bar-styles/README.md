# `ed menu-bar-styles`

`ed menu-bar-styles` is the command-line surface for the Menu Bar Styles page under Mac Utilities. It lists the original styles drawn for Edith, puts one behind the see-through menu bar on every display, turns it off, and turns it on or off for one display.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed menu-bar-styles ls`](./ls.md) | Lists every style with its shape and marks the one that is on. |
| [`ed menu-bar-styles status`](./status.md) | Reports the style, its light or dark look, and why each display shows it or not. |
| [`ed menu-bar-styles apply`](./apply.md) | Puts a style behind the menu bar. |
| [`ed menu-bar-styles off`](./off.md) | Turns the style off on every display. |
| [`ed menu-bar-styles display`](./display.md) | Turns the style on or off for one display. |

The style is a window below every other window that takes no clicks. It hides while the menu bar hides itself, stays out of full screen apps and needs macOS 26 or later, where the menu bar has no background of its own. Colour, light or dark look and shape adjustments live in Menu Bar Styles settings. Every command accepts `--json`, and every command except `ls` returns the same status object.
