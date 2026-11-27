# `ed screen-saver status`

[`ed screen-saver`](./README.md)

[The `ed` command line](../README.md)

```bash
ed screen-saver status [--json]
```

Reports whether the screen saver starts by itself, the chosen scene, the idle minutes it waits and how long until it starts, or what keeps it waiting. Does not change anything. Every command except `ls` prints this status. JSON output has `enabled`, `phase` (`off`, `waiting`, `blocked` or `showing`), `scene`, `sceneName`, `showing` (the scene on screen, or null), `idleMinutes`, `idleSeconds`, `startsInSeconds` (null unless waiting), `blockers` (each with `id` and `title`: `off`, `locked`, `displaySleep`, `saver`, `sharing`, `wakeHold`, `microphone`, `camera` or `fullScreen`), `wakeHolders` (the apps keeping the display awake), `manual`, `displays`, `frameRate`, `photoFolder`, `skipFullScreen` and a readable `summary`.
