# YouTube (`youtube`)

> 🇩🇪 [Deutsche Version](GrumpyYoutube)

Grumpy watches YouTube channels and automatically announces new uploads in a Discord channel – optionally with a role ping. No API key needed.

| | |
|---|---|
| Addon toggle | `addons.youtube` in `config.yml` |
| Settings | no YAML, everything lives in the database |
| Dashboard | yes – Inhalte & Automationen (Content & Automations) → Feeds → “YouTube” (area “Feeds”) |
| Channels/roles from config.yml | none |

## Purpose

“New video!” notifications for your own or friendly channels. Grumpy uses YouTube's public video feed (`feeds/videos.xml`), so you don't need a Google API key.

How watching works:
- All watched channels are checked every **10 minutes**.
- On the **first** check Grumpy only records the existing videos and posts **nothing**. Only videos uploaded afterwards are announced.
- At most **3 new videos** per channel per run, oldest first.
- The embed shows the video title with link, publish time and “YouTube” or your display name as author.
- If the newest video is deleted or made private, Grumpy does **not** re-post older videos.
- **10 failures in a row** → pause for **24 hours**, then an automatic retry.

## Setup

You need the **channel ID** (starts with `UC`, 24 characters). On YouTube: channel → “About” → “Share channel” → “Copy channel ID”, or from an address of the form `youtube.com/channel/UC…`. Handles like `@name` do **not** work.

### In the dashboard

1. **Content & Automations → Feeds**, section **YouTube**.
2. Enter “YouTube channel ID (UC…) or channel link” (a `youtube.com/channel/UC…` link is accepted), optionally a “Display name” (display name), pick the target channel and ping role.
3. Existing entries can be changed there (channel, ping role, display name) or removed.

![Feeds for RSS, YouTube and Twitch](images/dashboard/feeds-en.webp)

*Sample data: Feeds for RSS, YouTube and Twitch*

The dashboard checks channel permissions (Grumpy and you must be able to write there) and whether you would be allowed to mention the ping role yourself – when editing, also the one already stored if you leave it unchanged.

### Via command

```
/youtube add channel-id:UCxxxxxxxxxxxxxxxxxxxxxx channel:#videos ping-role:@YouTube label:MainChannel
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/youtube add` | Manage Server | Watches a channel. Options: `channel-id` (UC…, required; a `youtube.com/channel/…` link works too), `channel` (target channel, default: current channel), `ping-role` (optional), `label` (display name, optional, max. 100 characters). |
| `/youtube remove` | Manage Server | Stops the watch with the given `id` (see `/youtube list`). |
| `/youtube list` | Manage Server | Lists all watched channels with ID, target channel, display name, channel ID and ping role. |

## Settings

No YAML file. Per watch Grumpy stores:

| Field | Meaning |
|---|---|
| YouTube channel ID | `UC…`, 24 characters |
| Display name | optional, shown as author in the embed |
| Target channel | where upload notifications go |
| Ping role | optional |
| Seen videos | internal, prevents double posts |
| Failures / paused since | internal |

Limits: at most **10 YouTube channels per server**.

## Examples

### Scenario: Your own channel with a ping

1. Copy the channel ID.
2. `/youtube add channel-id:UC… channel:#new-videos ping-role:@Subscribers label:MTW`
3. On the next upload (announced at most about 10 minutes after it shows up in the feed) Grumpy pings @Subscribers.

## Troubleshooting

**“Invalid YouTube channel ID”** – The ID must start with `UC` and be 24 characters long. `@handle` links or video links don't work.

**Nothing arrives after adding** – Expected: the first check only sets the baseline.

**Video announced late** – YouTube sometimes updates the public feed with a delay; add up to 10 minutes of polling interval.

**Limit reached** – 10 channels per server.

## See also

- [RSS](GrumpyRss-EN) · [Twitch](GrumpyTwitch-EN)
- [Content & automations in the dashboard](Dashboard-Content-EN)
