# `ed screen-saver start`

[`ed screen-saver`](./README.md)

[The `ed` command line](../README.md)

```bash
ed screen-saver start [SCENE] [--json]
```

Fades the idle screen in on every display now, with the chosen scene or the scene you name. The key press that ran the command and anything in the first second are ignored; after that any key, click, scroll or mouse movement of more than a few points fades it out. It starts even while an app keeps the display awake, a call is on, Presenter is on or a full screen app is in front; while the screen is locked, the display sleeps or battery saver is on it exits with an error. An unknown scene exits with an error that names `ed screen-saver ls`.
