# Twitch (`twitch`)

> 🇩🇪 [Deutsche Version](GrumpyTwitch)

Grumpy announces when a watched Twitch streamer goes live – with title, game, viewer count and thumbnail, optionally with a role ping.

| | |
|---|---|
| Addon toggle | `addons.twitch` in `config.yml` |
| Settings | no module YAML; credentials `twitchClientId` / `twitchClientSecret` in `config.yml`, watches in the database |
| Dashboard | yes – Inhalte & Automationen (Content & Automations) → Feeds → “Twitch” (area “Feeds”) |
| Channels/roles from config.yml | none |

## Purpose

Live notifications for your community's streamers. Grumpy queries the Twitch API (Helix) every **5 minutes**.

- There is **exactly one** notification per livestream. Short API hiccups or a brief disconnect of the streamer don't trigger a second ping – a streamer only counts as offline after **two** consecutive checks without a stream.
- If the stream is already running when you add the streamer, the notification comes with the next check. A bot restart during a stream does not cause a second notification, because the live state is stored.
- The embed contains stream title, game, viewers, thumbnail and start time and links to `twitch.tv/<name>`.

## Setup

### 1. Create a Twitch app (once, bot operator)

Twitch does not allow anonymous queries. You need a free app:

1. <https://dev.twitch.tv/console/apps> → **Register Your Application**.
2. Any name, OAuth Redirect URL e.g. `http://localhost` (unused), any category.
3. Copy the **Client ID** and a new **Client Secret**.
4. Put them into `configs/config.yml` and **restart** the bot:

```yaml
twitchClientId: "your-client-id"
twitchClientSecret: "your-client-secret"
```

Without these values the module stays idle: watches are stored but not checked. The startup log then shows `twitch: enabled (no credentials — inactive)`. Grumpy fetches and renews the app token itself.

### 2. Add streamers – in the dashboard

1. **Content & Automations → Feeds**, section **Twitch**.
2. Enter “Twitch name or link” (Twitch name or link; `twitch.tv/name` is accepted), pick the target channel and optionally a ping role.
3. A streamer who is currently live is marked **LIVE** in the list. If credentials are missing, the dashboard tells you after saving.

![Feeds for RSS, YouTube and Twitch](images/dashboard/feeds-en.webp)

*Sample data: Feeds for RSS, YouTube and Twitch*

The dashboard checks channel permissions and whether you would be allowed to mention the ping role yourself – when editing, also the one already stored if you leave it unchanged.

### 2. Add streamers – via command

```
/twitch add login:streamername channel:#live ping-role:@Stream
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/twitch add` | Manage Server | Watches a streamer. Options: `login` (Twitch name, 3–25 characters; a `twitch.tv/…` link works too, required), `channel` (target channel, default: current channel), `ping-role` (optional). If credentials are missing, the watch is still saved and a hint is shown. |
| `/twitch remove` | Manage Server | Stops the watch with the given `id` (see `/twitch list`). |
| `/twitch list` | Manage Server | Lists all watches with ID, name, target channel, ping role; 🔴 = currently live. |

## Settings

In `configs/config.yml`:

| Key | Default | Meaning |
|---|---|---|
| `twitchClientId` | empty | Client ID of your Twitch app |
| `twitchClientSecret` | empty | Client secret of your Twitch app (keep it secret) |

Per watch in the database: Twitch name, target channel, ping role, live state (internal).
Limits: at most **10 streamers per server**.

## Examples

### Scenario: Announce community streamers

1. Enter the credentials, restart the bot.
2. For each streamer `/twitch add login:<name> channel:#live-now`.
3. When someone goes live, the embed appears within about 5 minutes. The next stream again gets exactly one notification.

## Troubleshooting

**“Twitch isn't configured yet”** – `twitchClientId`/`twitchClientSecret` are missing or the bot wasn't restarted afterwards.

**“Invalid Twitch username”** – Allowed: 3–25 characters, letters, digits and underscore.

**No notification although live** – Check client ID/secret (with a typo or revoked secret the log shows a `[twitch]` warning). If Grumpy can't write in the target channel, the stream is marked live but not announced – fix the permissions, the next stream will be announced.

**Limit reached** – 10 streamers per server.

## See also

- [YouTube](GrumpyYoutube-EN) · [RSS](GrumpyRss-EN)
- [Configuration](Configuration-EN)
- [Content & automations in the dashboard](Dashboard-Content-EN)
