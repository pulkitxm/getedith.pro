# Release inbox

[CLI reference](../README.md)

Release inbox keeps the RSS and Atom release feeds you choose. Enable
`releaseInbox`, then use [ed invoke](../invoke/README.md). Every operation returns
the inbox snapshot: `inbox` (with `feeds`, `entries`, `readIDs` and `savedIDs`),
`refreshing` (feed ids being fetched), `memoryAvailable` and an optional `issue`.

```sh
ed invoke releaseInbox releaseInbox.add --json '{"url":"https://example.com/releases.atom","title":"Example","group":"Tools"}'
ed invoke releaseInbox releaseInbox.refresh --timeout 1800
ed invoke releaseInbox releaseInbox.read
```

Copy feed and release ids from the `read` result.

## Operations

| Operation | Payload | Result |
| --- | --- | --- |
| `releaseInbox.read` | `{}` | The current snapshot |
| `releaseInbox.add` | `url`, `title`, optional `group` | Adds an HTTP or HTTPS feed |
| `releaseInbox.refresh` | optional `id` | Refreshes one feed, or every feed four at a time |
| `releaseInbox.group` | `id`, `group` | Changes a feed's project group |
| `releaseInbox.mark` | `id`, optional `read` (default `true`) | Marks a release read or unread |
| `releaseInbox.save` | `id` | Saves a release to Memory |
| `releaseInbox.remove` | `id` | Removes a feed with its cached releases and read state |
| `releaseInbox.dismissIssue` | `{}` | Clears the snapshot `issue` |

Refresh never marks releases read and never saves them. A feed that fails keeps
its cached releases and reports the reason in `feeds[].issue`, so check it even
when the call succeeds. A feed that is already refreshing is skipped. Each request
times out after 20 seconds of silence or 30 seconds in total and reads at most
2 MB, so refreshing many feeds can take longer than the default invoke timeout.

The inbox holds 40 feeds and the newest 50 releases per feed, and stops accepting
changes beyond 6 MB. Save needs Memory turned on and its backend reachable; it
sends the release through `memory.saveRelease`, leaves the release unsaved when
it fails, and does nothing for a release that is already saved. A second save of
the same release while the first is still running is refused.
