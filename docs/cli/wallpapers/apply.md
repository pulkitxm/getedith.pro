# `ed wallpapers apply`

[`ed wallpapers`](./README.md)

[The `ed` command line](../README.md)

```bash
ed wallpapers apply ID [--preset PRESET] [--display N|all] [--json]
```

Shows a scene behind every window. Without `--preset` the scene uses its first preset; without `--display` it keeps the display choice from last time, which starts as all displays. Applying also clears a manual pause. When Set the desktop picture to a still of the scene is on in Live Wallpapers settings, macOS also gets a still of the scene for each covered display, so the desktop looks right while the wallpaper rests and after Edith quits; Edith remembers each display's own picture once and puts it back with `off`. An unknown scene, preset or display exits with an error that names the command listing the valid ones.
