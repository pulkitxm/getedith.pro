# `ed memory capture`

[All commands](../README.md) · [Memory](./README.md)

Records a microphone memo with the same recorder as Memory > Capture.

```
ed memory capture [<action>] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<action>` | `start`, `stop`, `pause`, `resume`, `status`, `play`, `stop-playback`, `studio`, `remember`, `discard` | `status` | What to do with the current memo. |
| `--json` | flag | off | Emit the capture state as JSON. |

```sh
ed memory capture start --json
ed memory capture pause
ed memory capture resume
ed memory capture stop --json
ed memory capture play
ed memory capture studio --json
```

| Action | Result |
| --- | --- |
| `start` | Asks for microphone access if needed and starts a local WAV. A stopped memo must be remembered, sent or discarded first. |
| `pause` | Pauses input and the timer. |
| `resume` | Continues the same memo; paused time is not counted. |
| `stop` | Stops input and waits for the recording file to close. |
| `status` | Reads the phase, elapsed seconds and file path without touching the microphone. |
| `play` | Plays the stopped memo, or stops it when it is playing. |
| `stop-playback` | Stops playback. |
| `studio` | Copies the stopped memo into retained storage and adds it to Studio's Files library. |
| `remember` | Queues the memo for delivery to Memory; delivery retries until the backend is ready. |
| `discard` | Deletes the current memo. A copy already sent to Studio stays. |

`--json` returns the capture state: `phase` (`idle`, `recording`, `paused`,
`preview`), `duration` in seconds, `output` (the WAV path or null), `playing`,
`transcriptionAvailable`, `transcript`, `outcome`, `error` and the delivery
queue. A failed action exits with an unavailable error; `status` reports the last
error without failing.

The Voice capture shortcut, Control + Option + Command + D by default, opens
Capture and, once microphone access is allowed, starts or stops a memo. Change it
in Memory's settings or in Shortcuts settings.

Recording works without speech recognition. Live text appears only when
on-device recognition is already authorized, and Studio can transcribe the file
later. Leaving Capture, an audio write failure or a change of input device stops
recording and keeps the captured audio. Recordings live under Memory's extension
data; Studio copies are kept in its `Studio` subfolder.
