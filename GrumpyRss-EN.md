# RSS (`rss`)

> 🇩🇪 [Deutsche Version](GrumpyRss)

Grumpy reads RSS and Atom feeds and automatically posts new entries as an embed to a channel – optionally with a role ping.

| | |
|---|---|
| Addon toggle | `addons.rss` in `config.yml` |
| Settings | no YAML, everything lives in the database |
| Dashboard | yes – Inhalte & Automationen (Content & Automations) → Feeds → “RSS / Atom” (area “Feeds”) |
| Channels/roles from config.yml | none |

## Purpose

Blog articles, patch notes, forum posts, status pages – anything with an RSS or Atom feed lands in Discord automatically.

How polling works:
- All feeds are fetched every **10 minutes**.
- On the **first** fetch Grumpy only records the current state and posts **nothing** – otherwise an old blog would dump its entire history into the channel. Only entries that appear afterwards are posted.
- At most **5 new entries** per feed per run, oldest first.
- The embed contains title, link and up to 300 characters of description.
- If a feed fails **10 times in a row** (unreachable, invalid XML), Grumpy pauses it for **24 hours** and then retries automatically. The dashboard then shows “paused” (paused) or the number of failures.
- Only public `http(s)` addresses: internal or private addresses are rejected, also via redirects (see [Protection features](Security-EN)).

## Setup

### In the dashboard

1. **Content & Automations → Feeds**, section **RSS / Atom**.
2. Enter the feed URL, pick a channel, optionally a ping role, add.
3. Existing feeds can be moved there (channel, ping role) or removed.

![Feeds for RSS, YouTube and Twitch](images/dashboard/feeds-en.webp)

*Sample data: Feeds for RSS, YouTube and Twitch*

The dashboard checks that Grumpy can write and embed links in the channel, that **you** may write there, and that you would be allowed to mention the ping role yourself (non-mentionable roles only with “Mention @everyone, @here and All Roles”). When editing, this also applies to the ping role already stored if you leave it unchanged.

### Via command

```
/rss add url:https://example.org/feed.xml channel:#news ping-role:@Blog
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/rss add` | Manage Server | Subscribes to a feed. Options: `url` (RSS/Atom, required), `channel` (text or announcement channel, default: current channel), `ping-role` (optional). The reply contains the feed ID. |
| `/rss remove` | Manage Server | Removes the subscription with the given `id` (see `/rss list`). |
| `/rss list` | Manage Server | Lists all feeds of the server with ID, channel, URL and ping role. |

## Settings

No YAML file. Per feed Grumpy stores:

| Field | Meaning |
|---|---|
| Feed URL | absolute `http(s)` address of the feed |
| Channel | where new entries are posted |
| Ping role | optional, mentioned on every new entry |
| Seen entries | internal: which entries were already posted/marked as seen |
| Failures / paused since | internal: failure counter and pause timestamp |

Limits: at most **20 feeds per server**.

## Examples

### Scenario: A game's patch notes

1. Find the feed address of the patch notes page (often `/feed`, `/rss` or `.xml`).
2. `/rss add url:<feed URL> channel:#patchnotes`
3. After the first fetch (up to 10 minutes) the feed is “armed”. The next new article appears automatically.

## Troubleshooting

**“Invalid URL”** – Only full `http://` or `https://` addresses.

**“That URL points to an internal/private address …”** – Blocked for security reasons. Use the feed's public address.

**Nothing arrives after adding** – Expected: the first fetch only sets the baseline. Only new entries are posted.

**Feed “paused”** – 10 failures in a row. Check the URL in a browser; after 24 hours Grumpy retries automatically. A successful fetch resets the counter.

**Limit reached** – 20 feeds per server. Remove old ones with `/rss remove`.

## See also

- [YouTube](GrumpyYoutube-EN) · [Twitch](GrumpyTwitch-EN)
- [Content & automations in the dashboard](Dashboard-Content-EN)
- [Protection features](Security-EN)
