# `ed corvo`

Beta. Live Corvo sessions on this Mac and on the SSH machines Edith already
knows, plus one step that sets Corvo up everywhere. Corvo is the agent
terminal that ships inside the Corvo extension. `ed corvo` asks `corvo` on
this Mac and on every configured machine, the same way `ed agents` asks Herdr.

A machine without Corvo is not a failure. That host is listed with
`agentsEngine` false and an empty agent list, and `ed corvo install` sets it up.

## At a glance

| Command | What it does |
| --- | --- |
| `ed corvo` | Runs `ls`, which is the default subcommand |
| `ed corvo ls` | Live sessions on this Mac and every SSH machine |
| `ed corvo command <pane>` | The attach line for one pane |
| `ed corvo attach <pane>` | Attach this terminal to one pane |
| `ed corvo install` | Set up Corvo on this Mac |
| `ed corvo install --machine <name>` | Set up Corvo on one machine |
| `ed corvo install --all` | Set up Corvo on this Mac and every machine |
| `ed corvo install --status` | Report each setup step without changing anything |
| `ed corvo notify` | Post an Edith notification for a Corvo agent |
| `ed corvo models [<kind>]` | Models, effort levels and fast mode each agent offers |
| `ed corvo defaults` | The model, effort and fast mode every launch uses |
| `ed corvo send <pane> <message>` | Type a message now, when the agent finishes, or at a time |
| `ed corvo hooks` | Messages waiting for an agent to finish |
| `ed corvo layout` | Tabs, saved layouts, and agent terminals in the Edith window |
| `ed corvo space ls` | List open space windows |
| `ed corvo background` | Keep the sessions Edith starts running after Edith quits |
| `ed corvo activity` | Live provider sessions and approval requests |

The tab commands (`select`, `split`, `move`, `swap`, `gather`, `separate`,
`terminal`, `close-tab`, `close-others`, `close-right` and `close-all`) work
like their [`ed agents`](../agents/README.md) counterparts on the Corvo page.

## Setting up a machine

`ed corvo install` copies the Corvo that ships with Edith and checks it, finds
the coding agents on that machine, adds Corvo's hooks and skill to each one,
links the machine to this Mac, keeps the Corvo server running and accepts the
Corvo license. Steps that are already done are left alone, so it is safe to run
again. Each machine gets a checklist:

```sh
ed corvo install --machine build-box --json
ed corvo install --all --status
```

A step that needs a newer Corvo than the machine has is reported as such rather
than failing the others. Machines are added in Machines, never by Corvo.

## Notifications

`ed corvo notify` posts an Edith notification. With `--agent
<machine>/<pane>`, clicking it opens that agent on the Corvo page. Without
`--title`, it reads one JSON object from stdin with `title` and optionally
`reason`, `project`, `machine` and `pane`, which is what Corvo sends:

```sh
ed corvo notify --title "Needs you" --body "Approve the migration" --agent local/w1:p1
echo '{"title":"Build finished","project":"web-app"}' | ed corvo notify --json
```

While privacy mode hides agents, the notification leaves out the title and
body. Turning privacy mode on or off also tells Corvo, so its own screen hides
agent titles and previews too.

## Opening an agent

`ed app navigate corvo/agent/<machine>/<pane>` opens one agent on the Corvo
page. `<machine>` is `local` for this Mac, or the machine's name in lowercase
with every other character turned into a dash.

## Where to go next

- [`ed machines`](../machines/README.md) for the SSH directory these commands walk
- [`ed agents`](../agents/README.md) for the Herdr-based Agents page
- [`ed extensions`](../extensions/README.md) to turn the Corvo page on
- [All `ed` commands](../README.md)
