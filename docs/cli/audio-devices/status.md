# `ed audio-devices status`

[`ed audio-devices`](./README.md)

Lists every output and input, which one is in use, favorites, priority and
per-app routes. It reads only. Bare `ed audio-devices` runs the same command, and
`ls` and `list` are aliases.

```
ed audio-devices status [--json]
```

| Option | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit the full status object on stdout. |

```
$ ed audio-devices
KIND    NAME                  TRANSPORT    STATE   FAVORITE  PRIORITY
output  Synthetic Speakers    Built-in     in use  favorite  #2
output  Synthetic Headphones  Bluetooth            favorite  #1
input   Synthetic Microphone  USB          in use

APP     OUTPUT                STATE
Music   Synthetic Headphones  routed
```

A route's state is `routed`, `waiting for sound` (the app is not playing),
`same as system output`, `device not connected` (the app follows the system
output until it returns) or `audio access needed`.

`--json` returns `outputs` and `inputs` (each with `uid`, `name`, `transport`,
`selected`, `favorite`, `priority`, and `volume`, `muted` or `level` for the
device in use), `defaultOutput`, `defaultInput`, `favorites`, `outputPriority`,
`inputPriority` (each entry with `uid`, `name` and `connected`), `routes`,
`apps` (apps making sound that can be routed), `mediaKeys` (`off`, `listening`
or `needsAccessibility`) and `settings`.

## Where to go next

- [`ed audio-devices use`](./use.md)
- [All `ed audio-devices` commands](./README.md)
- [All `ed` commands](../README.md)
