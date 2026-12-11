# `ed wallpapers`

`ed wallpapers` is the command-line surface for the Live Wallpapers page under Media. It lists the animated scenes drawn for Edith, shows one behind every window on every display or on one display, loops a video of your own, and pauses, resumes or turns the wallpaper off.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed wallpapers ls`](./ls.md) | Lists every scene with its colour presets. |
| [`ed wallpapers status`](./status.md) | Reports what is on the desktop and why each display moves or rests. |
| [`ed wallpapers apply`](./apply.md) | Shows a scene on every display or on one. |
| [`ed wallpapers video`](./video.md) | Loops a video file of your own, muted and filling the screen. |
| [`ed wallpapers pause`](./pause.md) | Holds the wallpaper on its current frame. |
| [`ed wallpapers resume`](./resume.md) | Lets a paused wallpaper move again. |
| [`ed wallpapers off`](./off.md) | Turns the wallpaper off and puts each display's own desktop picture back. |

The wallpaper rests on its last frame by itself while every part of it is covered by windows, while the display sleeps or the screen is locked, while a full screen app owns the display, under battery saver, and on battery when Rest on battery is on in Live Wallpapers settings. Every command accepts `--json`, and every command except `ls` returns the same status object. The lock screen keeps its own picture: live wallpapers do not reach it.
