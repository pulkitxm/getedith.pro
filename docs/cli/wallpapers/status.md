# `ed wallpapers status`

[`ed wallpapers`](./README.md)

[The `ed` command line](../README.md)

```bash
ed wallpapers status [--json]
```

Reports whether a wallpaper is on, the scene and preset or the video, which displays it covers, and for each display whether it is moving or resting and why. Display numbers in the table are the ones `--display` takes. JSON output has `active`, `kind` (`scene` or `video`), `scene`, `sceneName`, `preset`, `presetName`, `video`, `target` and `targetName`, `paused`, `moving`, `state`, `restReason` (`paused`, `locked`, `displaySleep`, `saver`, `battery`, `fullScreen` or `covered`), `frameRate`, `balanced`, `syncStill`, `desktopPictures` (how many displays have a picture Edith will put back), `message` and `displays` (each with `id`, `number`, `name`, `width`, `height`, `scale`, `showing`, `moving` and `restReason`).
