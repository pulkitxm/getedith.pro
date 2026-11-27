# `ed cursor-effects status`

[`ed cursor-effects`](./README.md)

[The `ed` command line](../README.md)

```bash
ed cursor-effects status [--json]
```

Reports whether effects are on, the trail and click effect, the highlight ring, the spotlight shortcut and, when effects are paused, why. Does not change anything. JSON output has `enabled`, `trail`, `trailName`, `click`, `clickName`, `palette`, `length`, `size`, `leftClickColor`, `rightClickColor`, `ring`, `ringColor`, `spotlightMode`, `spotlightShortcut`, `spotlightShown`, `spotlightSize`, `spotlightDim`, `pauseInFullScreen`, `hideWhileSharing`, `excludedApps`, `paused`, `tracking` (Edith is following the pointer), `drawing` (a trail or click effect is fading right now) and `backgroundTesting`. `paused` is null or one of `locked`, `displaySleep`, `saver`, `excludedApp`, `fullScreen` and `sharing`.
