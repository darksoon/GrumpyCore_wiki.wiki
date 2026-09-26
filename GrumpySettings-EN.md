# Settings (`settings`)

> 🇩🇪 [Deutsche Version](GrumpySettings)

The `/settings` command edits the central `configs/config.yml` straight from Discord: turn modules on and off and set the central channel IDs. The dashboard offers the same under **Modules** and **Channels & roles**.

| | |
|---|---|
| Addon toggle | `addons.settings` in `config.yml` |
| Settings | no YAML of its own – writes to `configs/config.yml` (`addons.*`, `channels.*`) |
| Dashboard | yes – **Modules** (toggles) and **Channels & roles**, both on the main server only |
| Channels/roles from config.yml | all `channels.*` |

## Purpose

- Quickly disable a module without editing the file via SFTP.
- Set or move channels without restarting the bot.
- See at a glance which modules are active.

Grumpy writes the file **preserving comments** and atomically (first to a temp file, then renamed) – a crash mid-write never leaves a broken `config.yml`.

## Setup

### In the dashboard

- **Modules**: tiles with an on/off switch per module. Dashboard note: changes to the switches take effect after a bot restart.
- **Channels & roles**: all `channels.*` and `roles.*` as pickers.

Both pages are **global** (one `config.yml` for the whole bot) and are therefore only visible when you have selected the **main server** (`guildId`) in the dashboard. Details: [Dashboard: settings](Dashboard-Settings-EN).

### With commands

Just run `/settings …` on the main server – nothing to prepare.

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/settings addon module enabled` | Administrator | Turns `addons.<module>` on or off (autocomplete for the module name). **Takes effect only after a bot restart.** |
| `/settings channel key channel` | Administrator | Sets `channels.<key>` to the chosen channel. Takes effect **immediately**. |
| `/settings show` | Administrator | Shows all addon toggles with 🟢/🔴. |

**Channel keys for `/settings channel`:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`.

- `voice-lobby` and `radio` require a **voice channel**, all others a text or announcement channel.
- For `help`, `verify` and `support` Grumpy reminds you to repost the panel: `/help redeploy`, `/welcome setup-verify` or `/tickets setup-panel`.

**Module keys for `/settings addon`:** `welcome`, `mod`, `tickets`, `news`, `voice`, `help`, `customcmd`, `music`, `reactionroles`, `leveling`, `suggestions`, `polls`, `starboard`, `reminders`, `birthdays`, `rss`, `giveaways`, `serverstats`, `announcements`, `events`, `settings`, `youtube`, `twitch`, `triggers`, `invites`, `embed`, `temproles`, `minecraft`.

## Settings

The module has no YAML of its own. It edits these blocks in `configs/config.yml` (full reference: [Configuration](Configuration-EN)):

| Key | Default | Meaning |
|---|---|---|
| `addons.<module>` | `true` | Module loaded (commands, listeners, background jobs). `false` = skipped entirely at startup |
| `channels.<key>` | `""` | Central channel ID for that purpose |

Roles (`roles.*`) are set in the dashboard under **Channels & roles** or directly in the file – there is no subcommand for them.

## Why do addon toggles need a restart?

At startup Grumpy only loads modules whose toggle is on; disabled modules are not registered at all and their background jobs are not started. A toggle flipped at runtime therefore only lands in the file and takes effect on the next start. `/settings addon` and the dashboard both point this out. Channel IDs, on the other hand, are read fresh on every use – they apply immediately.

## Examples

### Scenario: temporarily disable the starboard

1. `/settings addon module:starboard enabled:false`
2. Restart the bot (Pelican: "Restart").
3. `/settings show` shows `🔴 starboard`; the `/starboard` commands are gone.

### Scenario: use a new support channel

1. `/settings channel key:support channel:#support-new`
2. `/tickets setup-panel panel-id:support` – posts the panel (as long as the panel has no channel of its own in `tickets.yml`).

## Troubleshooting

**Module stays active/inactive after `/settings addon`** – Restart missing. Addon toggles only apply at the next start.

**"Wrong channel type"** – `voice-lobby` and `radio` need a voice channel, all other keys a text channel.

**"config.yml could not be written"** – Check file permissions in the container (the bot must be able to write `configs/`) and whether the file is valid YAML.

**`/settings` not visible** – It is intended only for members with the Administrator permission.

## See also

- [Configuration](Configuration-EN)
- [Dashboard: settings](Dashboard-Settings-EN)
- [Permission model](Permissions-EN)
