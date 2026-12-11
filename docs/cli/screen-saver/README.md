# `ed screen-saver`

`ed screen-saver` is the command-line surface for the Screen Saver page under Media. It lists the idle scenes drawn for Edith, shows one now or fades it out, chooses the scene, and sets how many idle minutes pass before it starts by itself.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed screen-saver status`](./status.md) | Reports the scene, when it starts and what keeps it waiting. |
| [`ed screen-saver ls`](./ls.md) | Lists every idle scene. |
| [`ed screen-saver start`](./start.md) | Shows the screen saver now, with the chosen scene or one you name. |
| [`ed screen-saver stop`](./stop.md) | Fades the screen saver out. |
| [`ed screen-saver use`](./use.md) | Chooses the scene shown when idle. |
| [`ed screen-saver after`](./after.md) | Sets the idle minutes before it starts. |
| [`ed screen-saver on`](./on.md) | Lets it start by itself when idle. |
| [`ed screen-saver off`](./off.md) | Stops it from starting by itself. |

The screen saver is an Edith-drawn idle screen, not a macOS screen saver, and it never locks the Mac. It waits instead of starting while an app keeps the display awake (video, calls), the microphone or camera is in use, Presenter is on (Edith cannot see screen sharing without Presenter), a full screen app is in front (unless Wait while a full screen app is in front is off in Screen Saver settings), or battery saver is on. It ends at once when the display sleeps or the screen locks. Every command accepts `--json`.
