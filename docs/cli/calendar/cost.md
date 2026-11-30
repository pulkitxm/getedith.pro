# `ed calendar cost`

Finds an event by exact ID, exact title or an unambiguous title fragment and
estimates what it costs from the headcount and hourly rates you pass. The
estimate is private: nothing is saved, and attendee names and addresses are
never read into it.

```text
ed calendar cost <event> --scenario <people>x<rate>[,<people>x<rate>...] [--scenario ...]
    [--minutes <n>] [--overhead <percent>] [--currency <code>] [--json]
```

Each `--scenario` is one staffing plan. A group is a headcount, `x` and an
hourly rate, and commas join groups at different rates. Put a name and `=` in
front to label the plan, such as `Leads=3x120`; otherwise it is `Scenario 1`,
`Scenario 2` and so on. Pass 1 to 4 scenarios. With two or more, the first two
are compared.

| Option | Meaning |
| --- | --- |
| `--minutes` | Meeting length, 1 through 1440. Defaults to the event's own length, rounded to the nearest minute |
| `--overhead` | Percent added to every hourly rate for benefits and overhead, 0 through 300. Defaults to 0 |
| `--currency` | Three-letter currency code for the totals. Defaults to the system currency |

The math is `people x rate x (1 + overhead / 100) x minutes / 60` per group.
Hourly cost is rounded to cents and the total to the nearest whole currency
unit, with halves rounded up.

Plain output is the same summary the Calendar page copies:

```text
$ ed calendar cost planning --scenario "Everyone=6x90" --scenario "Leads=3x120" --currency USD
Meeting cost estimate
Weekly planning, Nov 13, 2026 at 10:00 AM

Everyone: $540 for 6 people
  6 people at $90 an hour
Leads: $360 for 3 people
  3 people at $120 an hour
Difference, Everyone vs Leads: $180

Assumptions, edit as needed
Duration: 60 min
Overhead: 0% on top of hourly rates
Hourly rates are estimates entered by hand, not salary records.
Totals are rounded to the nearest whole USD.
```

JSON adds the numbers and the same `summary` text:

```json
{
  "action": "cost",
  "currency": "USD",
  "difference": 180,
  "id": "event-42",
  "minutes": 60,
  "overheadPercent": 0,
  "scenarios": [
    {
      "groups": [{ "headcount": 6, "hourlyRate": 90 }],
      "headcount": 6,
      "hourlyCost": 540,
      "name": "Everyone",
      "total": 540
    },
    {
      "groups": [{ "headcount": 3, "hourlyRate": 120 }],
      "headcount": 3,
      "hourlyCost": 360,
      "name": "Leads",
      "total": 360
    }
  ],
  "start": "2026-11-13T10:00:00Z",
  "summary": "Meeting cost estimate\n...",
  "title": "Weekly planning"
}
```

`difference` is the first total minus the second, and `null` with one
scenario. Exit 2 means a scenario, length, overhead or currency was invalid, a
scenario had nobody in it, or the event is all day and `--minutes` was not
passed. Exit 3 means the event was not found or the title matched more than one
event. Exit 4 means the app or calendar is unavailable. Invalid options and
scenarios with nobody in them exit before the app is contacted. The length is
measured in real minutes, so a meeting that spans a daylight saving change is
priced for the time it actually takes.

On the Calendar page, Cost on a timed event opens the same estimate with two
editable scenarios seeded from the invitation's headcount: everyone who has
not declined, and the required attendees only. Only the counts are taken from
the event.

- [`ed calendar`](./README.md)
- [`ed calendar ls`](./ls.md)
- [All command groups](../README.md)
