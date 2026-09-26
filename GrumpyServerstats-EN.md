# Server stats (`serverstats`)

> 🇩🇪 [Deutsche Version](GrumpyServerstats)

Live counters as channel names: Grumpy regularly renames a voice or text channel, e.g. to "👥 Members: 1234" or "🎮 Minecraft: 17 online".

| | |
|---|---|
| Addon toggle | `addons.serverstats` in `config.yml` |
| Settings | no YAML – counters live in the database |
| Dashboard | yes – Content & automations → Server counters |
| Channels/roles from config.yml | none |

## Purpose

Numbers everyone sees in the channel list without typing a command – members, humans without bots, bots, boosts or Minecraft players across all servers.

## Setup

Tip: create a dedicated category "📊 Stats" with locked voice channels (nobody may join). Grumpy needs "Manage Channels" there.

### In the dashboard

**Content & automations → Server counters → Attach counter**: choose a "voice or text channel", select "what is counted" and optionally adjust the template. Templates can be changed later; changes apply on the next run.

![Server counters for members and Minecraft players](images/dashboard/zaehler.webp)

*Sample data: Server counters for members and Minecraft players*

Counters rename channels. That is why attaching, changing and removing a counter in the dashboard requires "Manage Channels" yourself (when attaching, also in the chosen channel), in addition to the **Counters: Edit** area. Without it you see "Zähler benennen Kanäle um — dafür brauchst du „Kanäle verwalten“." (counters rename channels – you need Manage Channels).

### With commands

```
/serverstats add channel:#stats-1 type:Members (total)
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/serverstats add channel type [template]` | Manage Server | Attaches a counter to the channel and renames it immediately. `template` with `{count}` as the number (max. 90 characters). |
| `/serverstats remove channel` | Manage Server | Detaches the counter from the channel. The channel stays and keeps its last name. |
| `/serverstats list` | Manage Server | All counters with channel, type and template. |

## Settings

No YAML. For each counter Grumpy stores: channel, type, template and the last written value.

### Counter types

| Type | Choice in the command | In the dashboard | Default template |
|---|---|---|---|
| `members` | Members (total) | Total members | `👥 Members: {count}` |
| `humans` | Humans (non-bot) | Humans (no bots) | `🙋 Humans: {count}` |
| `bots` | Bots | Bots | `🤖 Bots: {count}` |
| `boosts` | Server boosts | Server boosts | `💎 Boosts: {count}` |
| `mc_players` | Minecraft players (all servers) | Minecraft players (all servers) | `🎮 Minecraft: {count} online` |

| Rule | Value |
|---|---|
| Update | every 10 minutes (Discord only allows 2 renames per channel in 10 minutes) |
| Rename | only when the value has changed |
| Max. counters per server | 10 |
| Channel types | voice or text channel |
| Deleted channel | counter is removed automatically |

`mc_players` is the sum of players on all reachable servers from the [Minecraft module](GrumpyMinecraft-EN). If that module is off or hasn't polled yet, it shows `0`.

## Examples

### Scenario: stats category

```
/serverstats add channel:🔊stats-1 type:Members (total)
/serverstats add channel:🔊stats-2 type:Server boosts template:💜 Boosts: {count}
/serverstats add channel:🔊stats-3 type:Minecraft players (all servers)
```

### Scenario: custom wording

`/serverstats add channel:#counter type:Humans (non-bot) template:🙋 People: {count}`

## Troubleshooting

**Channel name does not change** – Grumpy lacks "Manage Channels" on the channel, or the value hasn't changed since the last run. Wait up to 10 minutes.

**"Humans"/"Bots" number is stuck** – These types need the complete member list; if it isn't fully loaded Grumpy skips the update and tries again on the next run.

**Minecraft counter shows 0** – [Minecraft module](GrumpyMinecraft-EN) off, no servers configured, or all offline.

**"Counter not found" on `remove`** – No counter is attached to that channel; check with `/serverstats list`.

## See also

- [Minecraft](GrumpyMinecraft-EN)
- [Dashboard: content & automations](Dashboard-Content-EN)
