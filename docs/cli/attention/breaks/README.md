# `ed attention breaks`

Manages screen break nudges. Breaks are off until you turn them on. Once on,
Attention counts active screen time and nudges you once when the interval is
reached: a notification with Take break, Snooze and Skip actions, a notch
activity, and the Focus card on Home. The state and history stay on this Mac
and work whether Edith's main window is open or closed.

## Commands

- [`ed attention breaks status`](./status.md)
- [`ed attention breaks on`](./on.md)
- [`ed attention breaks off`](./off.md)
- [`ed attention breaks start`](./start.md)
- [`ed attention breaks snooze`](./snooze.md)
- [`ed attention breaks skip`](./skip.md)
- [`ed attention breaks pause`](./pause.md)
- [`ed attention breaks resume`](./resume.md)
- [`ed attention breaks history`](./history.md)

A bare `ed attention breaks` runs `status`. `ed attention break` is an alias.

## How active time is counted

- Time counts while the most recent keyboard, mouse or trackpad input is less
  than a minute old. Shorter idle stretches stop the count without resetting it.
- Idle or away time of at least the reset time (5 minutes by default), a locked
  screen, sleep, or a gap of that length while Edith was not running counts as a
  natural break and starts a new cycle.
- While Presenter is active, including when it turned on automatically for screen
  sharing, or while a focus session is running, a due break is held and any
  visible nudge is withdrawn. The nudge appears once the hold ends.
- A nudge that gets no answer for 10 more minutes of active time is recorded as
  missed and the next cycle starts.
- Nudges come only from this live count. Attention never schedules one-off
  reminders.

## Power and permissions

The coach checks activity every 30 seconds only while breaks are on and the Mac
is awake. With breaks off it does no periodic work. The count lives in memory
and `break-coach.json` is written only when the cycle changes (a nudge, snooze,
break, skip, pause or settings change) and when Attention stops. Outcomes are
appended to `break-history.jsonl`, both in the Attention data directory, and
history keeps the last 90 days and at most 2,000 outcomes.

Edith asks macOS for notification permission only when you turn breaks on, from
the Focus tab or with `ed attention breaks on`. Without permission the nudge
still appears in the notch and on the Focus card.

## Where to go next

- [`ed attention`](../README.md)
- [`ed attention focus`](../focus/README.md)
- [`ed attention rules`](../rules/README.md)
