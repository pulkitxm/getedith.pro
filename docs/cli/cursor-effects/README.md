# `ed cursor-effects`

`ed cursor-effects` is the command-line surface for the Cursor Effects page under Mac Utilities. It lists the original trail styles and click effects drawn for Edith, applies a trail, picks the click effect and turns every effect off.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed cursor-effects ls`](./ls.md) | Lists trail styles and click effects and marks the ones in use. |
| [`ed cursor-effects status`](./status.md) | Reports the trail, click effect, highlight ring, spotlight shortcut and why effects are paused. |
| [`ed cursor-effects apply`](./apply.md) | Turns effects on with one trail style. |
| [`ed cursor-effects click`](./click.md) | Chooses the ripple, burst or ring click effect, or none. |
| [`ed cursor-effects off`](./off.md) | Turns the trail, click effects and highlight ring off. |

Effects draw in one transparent, click-through window per display and need no macOS permission. The spotlight is held with its shortcut (Control Option S unless you change it) and cannot be started from the command line. Colours, trail length and size, click colours, the ring and the apps without effects are in Cursor Effects settings and `ed config`. Effects pause in apps you exclude, behind full screen apps, while Presenter says the screen is shared, on battery saver and while the Mac is locked.
