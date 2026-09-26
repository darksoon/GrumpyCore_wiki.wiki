# Configuration

> 🇩🇪 [Deutsche Version](Configuration)

Grumpy reads its settings from two levels:

| Level | File | Contents |
|---|---|---|
| **Central config** | `configs/config.yml` | token, main server, language, module toggles, central channels and roles, presence, logging, dashboard |
| **Module settings** | `configs/modules/<module>.yml` | behaviour of individual modules (texts, thresholds, panels …) |

Many modules without a YAML (feeds, triggers, custom commands …) store their entries in the **database** and are managed by command or in the dashboard.

You can edit almost everything in the [dashboard](Dashboard-Settings-EN) as well. The `configs/` folder can be moved with the environment variable `CONFIG_DIR`.

## config.yml – reference

### Basics

| Key | Default | Meaning |
|---|---|---|
| `token` | – (required) | Bot token. Overridden by the env variable `DISCORD_TOKEN`. |
| `guildId` | – (required) | ID of the **main server**. Slash commands are registered only here; global settings in the dashboard can only be changed here. Env: `GUILD_ID`. |
| `language` | `de` | Language of the bot texts: `de` or `en` |
| `errorWebhook` | empty | Discord webhook URL for crash and error reports (see [backups & logs](Backups-and-Logs-EN#error-webhook)) |
| `twitchClientId` | empty | Client ID of a Twitch app (dev.twitch.tv). Without it the [Twitch module](GrumpyTwitch-EN) stays inactive. |
| `twitchClientSecret` | empty | Client secret of the Twitch app |

### `addons` – module toggles

Each module can be turned off individually. The default is `true` everywhere. A disabled module is not loaded at all at startup: no commands, no listeners, no background jobs.

> **Important:** Toggles take effect only **after a restart** – no matter whether you change them in the file, via `/settings addon` or in the dashboard.

| Key | Module |
|---|---|
| `addons.welcome` | [Welcome & verification](GrumpyWelcome-EN) |
| `addons.mod` | [Moderation](GrumpyMod-EN) |
| `addons.tickets` | [Tickets](GrumpyTickets-EN) |
| `addons.news` | [News](GrumpyNews-EN) |
| `addons.voice` | [Voice channels](GrumpyVoice-EN) |
| `addons.help` | [Help](GrumpyHelp-EN) |
| `addons.customcmd` | [Custom commands](GrumpyCommands-EN) |
| `addons.music` | [Radio](GrumpyMusic-EN) |
| `addons.reactionroles` | [Self-assignable roles](GrumpyReactionRoles-EN) |
| `addons.leveling` | [Levels & XP](GrumpyLeveling-EN) |
| `addons.suggestions` | [Suggestions](GrumpySuggestions-EN) |
| `addons.polls` | [Polls](GrumpyPolls-EN) |
| `addons.starboard` | [Starboard](GrumpyStarboard-EN) |
| `addons.reminders` | [Reminders](GrumpyReminders-EN) |
| `addons.birthdays` | [Birthdays](GrumpyBirthdays-EN) |
| `addons.rss` | [RSS](GrumpyRss-EN) |
| `addons.giveaways` | [Giveaways](GrumpyGiveaways-EN) |
| `addons.serverstats` | [Server stats](GrumpyServerstats-EN) |
| `addons.announcements` | [Announcements](GrumpyAnnouncements-EN) |
| `addons.events` | [Events](GrumpyEvents-EN) |
| `addons.settings` | [Settings (`/settings`)](GrumpySettings-EN) |
| `addons.youtube` | [YouTube](GrumpyYoutube-EN) |
| `addons.twitch` | [Twitch](GrumpyTwitch-EN) |
| `addons.triggers` | [Triggers](GrumpyTriggers-EN) |
| `addons.invites` | [Invites](GrumpyInvites-EN) |
| `addons.embed` | [Embed builder](GrumpyEmbed-EN) |
| `addons.temproles` | [Temporary roles](GrumpyTempRoles-EN) |
| `addons.minecraft` | [Minecraft](GrumpyMinecraft-EN) |

### `channels` – central channels

All channel IDs in one place. Leave empty if you don't use the feature. In the dashboard: **Kanäle & Rollen** (channels & roles); by command: `/settings channel`.

| Key | Default | Used for |
|---|---|---|
| `channels.welcome` | empty | welcome and goodbye messages |
| `channels.verify` | empty | verification panel (posted automatically) |
| `channels.mod-log` | empty | mod log, server audit, dashboard changes |
| `channels.alert` | empty | anti-nuke and raid alerts |
| `channels.staff` | empty | staff channel for manual mod actions/notices |
| `channels.support` | empty | ticket panel (fallback when a panel has no channel of its own) |
| `channels.ticket-log` | empty | ticket logs and transcripts |
| `channels.news` | empty | target channel for [news](GrumpyNews-EN) |
| `channels.voice-lobby` | empty | lobby for "join to create" ([voice channels](GrumpyVoice-EN)) |
| `channels.help` | empty | help hub (posted automatically) |
| `channels.radio` | empty | voice channel for the passive radio |
| `channels.suggestions` | empty | suggestion board (fallback for `suggestions.yml`) |
| `channels.starboard` | empty | starboard channel (fallback for `starboard.yml`) |
| `channels.levelup` | empty | level-up cards: empty = same channel, `dm` = direct message, otherwise a channel ID |

> Module channels with their own `channelId` in the module YAML take precedence. If nothing is set there, Grumpy uses the central channel.

### `roles` – central roles

| Key | Default | Used for |
|---|---|---|
| `roles.unverified` | empty | given on join and removed after verification |
| `roles.member` | empty | given after successful verification |
| `roles.support` | `[]` | roles allowed to act on `/report` notices (in addition to "Moderate Members"). **Not** for tickets – ticket access is set per category in `tickets.yml`. |
| `roles.alert-ping` | empty | role pinged on anti-nuke alerts (optional) |

### `presence` – status below the bot name

| Key | Default | Meaning |
|---|---|---|
| `presence.enabled` | `true` | show own activities (prevents Discord's automatic "In voice") |
| `presence.status` | `online` | `online`, `idle`, `dnd` or `invisible` |
| `presence.rotateSeconds` | `60` | rotation interval of the activities (15–3600 s) |
| `presence.activities` | 3 examples | list of texts, max. 128 characters |

Activity format: `"<Verb> <Text>"` with `Watching`, `Playing`, `Listening to`, `Streaming` or `Competing in`. Without a known verb the text is shown as a custom status – then it is fully visible in the member panel. For `Watching`/`Listening to` Discord shows the verb only in the profile popup.

### `logging` – file logs

| Key | Default | Meaning |
|---|---|---|
| `logging.enabled` | `true` | also write console output to `logs/latest.log` |
| `logging.dir` | `logs` | log folder (relative to the working directory) |
| `logging.retentionDays` | `7` | keep archived logs for this many days (0 = forever, max. 365) |
| `logging.captureStderr` | `true` | also capture error output (stderr) |
| `logging.maxSizeMb` | `50` | rotate `latest.log` at runtime above this size (0 = never) |

Details: [backups & logs](Backups-and-Logs-EN#logs).

### `dashboard` – web dashboard

Off by default. Setup and usage: [dashboard](Dashboard-EN).

| Key | Default | Meaning |
|---|---|---|
| `dashboard.enabled` | `false` | start the dashboard |
| `dashboard.port` | `3100` | port of the built-in web server |
| `dashboard.host` | `0.0.0.0` | address to listen on |
| `dashboard.publicUrl` | `https://dash.minetechworld.de` | public address behind the reverse proxy. The OAuth redirect is `<publicUrl>/auth/callback`. With `https://` cookies are set as `Secure`. |
| `dashboard.clientId` | empty | client ID of the Discord app. Env `DASHBOARD_CLIENT_ID` wins. |
| `dashboard.clientSecret` | empty | client secret of the Discord app. Env `DASHBOARD_CLIENT_SECRET` wins. |
| `dashboard.sessionSecret` | empty | key for signed cookies. Empty = derived from the client secret (stable across restarts); since 2.1.1 the log then shows a warning at startup. Better set your own random secret – changing it logs everyone out once. Env `DASHBOARD_SESSION_SECRET` wins. |
| `dashboard.trustProxy` | `172.18.0.1`, `127.0.0.1`, `::1` | addresses/networks of the reverse proxy whose `X-Forwarded-For` is trusted – by default only the Docker gateway through which the proxy reaches the container, plus loopback. Keep it as narrow as possible. The default valid up to 2.1.0 (`127.0.0.1`, `::1`, `172.16.0.0/12`) is switched to the new one automatically if it is still unchanged in the file. |
| `dashboard.allowedGuildIds` | `[]` | optional: only allow these server IDs in the dashboard. Empty = all servers Grumpy is on. Anyone who is not a member of any allowed server cannot log in. |
| `dashboard.access.enabled` | not set | enable role rules for dashboard access |
| `dashboard.access.roles` | not set | list (max. 30) of `roleId` and `grants` (area → `view` or `edit`) |

If client ID or secret are missing, the dashboard does not start; the console names the reason (`[dashboard] enabled but not started: …`).

The `access` block is best maintained in the dashboard under **Dashboard-Zugriff** (dashboard access, see [dashboard](Dashboard-EN)). Example:

```yaml
dashboard:
  access:
    enabled: true
    roles:
      - roleId: "123456789012345678"
        grants:
          tickets: edit
          cases: view
```

Possible areas for `grants`: `overview`, `modules`, `core`, `tickets`, `cases`, `giveaways`, `minecraft`, `create`, `reactionroles`, `commands`, `feeds`, `counters`, `leveling`, `temproles`, `invites`, `starboard`, `suggestions`, `birthdays`, `radio`.

### Example of a complete config.yml

```yaml
token: "BOT_TOKEN"
guildId: "123456789012345678"
language: "en"
errorWebhook: ""
twitchClientId: ""
twitchClientSecret: ""

addons:
  welcome: true
  mod: true
  tickets: true
  music: false          # radio not needed
  # … all other modules, missing ones are added by auto-heal with true

channels:
  welcome: "…"
  verify: "…"
  mod-log: "…"
  alert: "…"
  support: "…"
  ticket-log: "…"
  help: "…"
  levelup: ""

roles:
  unverified: "…"
  member: "…"
  support: ["…"]
  alert-ping: ""

presence:
  enabled: true
  status: "online"
  rotateSeconds: 60
  activities:
    - "Playing /help"

logging:
  enabled: true
  dir: "logs"
  retentionDays: 7
  captureStderr: true
  maxSizeMb: 50

dashboard:
  enabled: true
  port: 3100
  host: "0.0.0.0"
  publicUrl: "https://dash.example.org"
  clientId: ""          # better via env
  clientSecret: ""      # better via env
  sessionSecret: ""
```

## Auto-heal

On every start Grumpy repairs `config.yml` without touching your values or comments:

- missing `addons.*` toggles are added with `true`,
- missing `channels.*` entries get the placeholder `CHANNEL_ID` (empty for `levelup`),
- missing `logging`, `presence` and `dashboard` blocks are created with defaults,
- deprecated keys (`message-ids`, `ownerIds`) are removed.

The console then reports `auto-healed configs/config.yml — …`. If a section is broken (e.g. `addons:` as a list instead of a key/value block), Grumpy stops with an understandable message. So after an update you don't have to edit the file by hand – just fill in new IDs.

## Module YAMLs

On first start every module with its own settings creates `configs/modules/<module>.yml` with defaults. In the dashboard you find them under **Module → <module name>**.

| File | Module |
|---|---|
| `welcome.yml` | [Welcome & verification](GrumpyWelcome-EN) |
| `mod.yml` | [Moderation](GrumpyMod-EN) |
| `tickets.yml` | [Tickets](GrumpyTickets-EN) |
| `voice.yml` | [Voice channels](GrumpyVoice-EN) |
| `help.yml` | [Help](GrumpyHelp-EN) |
| `music.yml` | [Radio](GrumpyMusic-EN) |
| `reactionroles.yml` | [Self-assignable roles](GrumpyReactionRoles-EN) |
| `leveling.yml` | [Levels & XP](GrumpyLeveling-EN) |
| `suggestions.yml` | [Suggestions](GrumpySuggestions-EN) |
| `polls.yml` | [Polls](GrumpyPolls-EN) |
| `starboard.yml` | [Starboard](GrumpyStarboard-EN) |
| `birthdays.yml` | [Birthdays](GrumpyBirthdays-EN) |
| `news.yml` | [News](GrumpyNews-EN) |
| `invites.yml` | [Invites](GrumpyInvites-EN) |
| `minecraft.yml` | [Minecraft](GrumpyMinecraft-EN) |

All other modules (announcements, events, giveaways, RSS, YouTube, Twitch, triggers, custom commands, embed builder, temporary roles, server stats, reminders) have no YAML – their entries live in the database.

**Applying changes:** The dashboard reloads the file right after saving. If you edit the file by hand, use the module's `reload` subcommand (e.g. `/mod reload`, `/welcome reload`, `/tickets reload`, `/voice reload`, `/radio reload`, `/help reload`, `/birthday reload`, `/invites reload`) or restart.

### What happens with errors in a module YAML?

Grumpy is as gentle as possible:

1. **Missing fields** (new in a later version) are filled with defaults and written to the file. Comments and your values stay.
2. **Individual invalid values** (wrong type, typo in a choice value, broken list entry): **only that field** falls back to its default, everything else stays in effect. The wrong value remains in the file so you can fix it. Console and error webhook list the affected fields.
3. **File not readable at all** (YAML syntax error, no key/value structure): your file is saved as `<module>.broken.yml` and replaced with defaults. Grumpy reports this in the console and via webhook as well.

A `reload` command shows you validation errors directly instead of silently keeping the old values.

## Embed fields

Many modules allow freely designed embeds (welcome, panels, level-up …). The module pages only list the path, e.g. `join.embed`. These sub-fields exist:

| Field | Meaning | Limit |
|---|---|---|
| `title` | title | 256 characters |
| `description` | main text | 4096 characters |
| `color` | colour as `"#5865F2"` or a number | – |
| `url` | link of the title (only `http(s)://`) | – |
| `thumbnail` | small image top right (URL) | – |
| `image` | large image at the bottom (URL) | – |
| `author.name` | author line | 256 characters |
| `author.iconUrl` | icon next to the author (URL) | – |
| `author.url` | link of the author line (only `http(s)://`) | – |
| `footer.text` | footer | 2048 characters |
| `footer.iconUrl` | footer icon (URL) | – |
| `fields[].name` | field name | 256 characters, max. 25 fields |
| `fields[].value` | field content | 1024 characters |
| `fields[].inline` | show side by side (`true`/`false`) | – |
| `timestamp` | show the current timestamp (`true`/`false`) | – |

Image URLs are only used if they start with `http://` or `https://` after placeholders are replaced – that's why e.g. `thumbnail: "%user_avatar%"` works.

### Placeholders

You can use placeholders wrapped in percent signs in texts and URLs:

| Placeholder | Becomes |
|---|---|
| `%user%`, `%user_name%`, `%user_tag%` | user name |
| `%user_mention%` | mention `@user` |
| `%user_id%` | user ID |
| `%user_avatar%` | avatar URL |
| `%user_created_date%` | account created (Discord timestamp) |
| `%member_joined_date%` | joined the server |
| `%member_nickname%` | server nickname (otherwise user name) |
| `%guild_name%` | server name |
| `%guild_id%` | server ID |
| `%guild_icon%` | server icon URL |
| `%guild_members%` | member count |
| `%guild_owner_id%` | ID of the server owner |
| `%guild_created_date%` | server created |
| `%now_date%` | now (date/time) |
| `%now_relative%` | now (relative, "a few seconds ago") |

Some modules add their own placeholders (e.g. level, ticket number) – those are listed on the module page. Unknown placeholders are left unchanged.

## Environment variables

At startup Grumpy reads a `.env` in the working directory (if present). Environment variables take precedence over the file – that keeps secrets out of the YAML.

| Variable | Default | Meaning |
|---|---|---|
| `DISCORD_TOKEN` | – | overrides `token` |
| `GUILD_ID` | – | overrides `guildId` |
| `CONFIG_DIR` | `configs` | folder for `config.yml` and `modules/` |
| `DATABASE_PROVIDER` | `sqlite` | database backend. This version supports only `sqlite` at runtime. |
| `DATABASE_URL` | `file:./grumpy.db` | path of the SQLite file (the Pelican egg sets `file:./database.sqlite`) |
| `NODE_ENV` | – | `development` = more verbose logs and warnings about missing translations; `production` for operation |
| `DASHBOARD_CLIENT_ID` | – | overrides `dashboard.clientId` |
| `DASHBOARD_CLIENT_SECRET` | – | overrides `dashboard.clientSecret` |
| `DASHBOARD_SESSION_SECRET` | – | overrides `dashboard.sessionSecret` |
| `PELICAN_API_KEY` | – | client API key of the Pelican panel for the [Minecraft module](GrumpyMinecraft-EN); overrides `pelican.apiKey` in `minecraft.yml` – but only as long as `pelican.url` points to the panel from `PELICAN_URL` |
| `PELICAN_URL` | default panel address | Panel that `PELICAN_API_KEY` belongs to. If `pelican.url` in `minecraft.yml` points to a different panel, the key from the environment is not used. |
| `FFMPEG_PATH` | bundled ffmpeg | path to ffmpeg for the radio. Empty = Grumpy uses the bundled `ffmpeg-static`. |

## See also

- [First setup](First-Setup-EN)
- [Settings editor in the dashboard](Dashboard-Settings-EN)
- [Settings by command (`/settings`)](GrumpySettings-EN)
- [Troubleshooting](Troubleshooting-EN)
