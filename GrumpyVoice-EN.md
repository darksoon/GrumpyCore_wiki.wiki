# Voice channels (`voice`)

> 🇩🇪 [Deutsche Version](GrumpyVoice)

"Join-to-create": anyone who joins a lobby voice channel instantly gets their own voice channel and is moved into it. The owner controls it via `/voice` or a button panel in the channel chat. Grumpy cleans up empty channels automatically.

| | |
|---|---|
| Addon toggle | `addons.voice` in `config.yml` |
| Settings | `configs/modules/voice.yml` (dashboard: Modules → Voice channels) |
| Dashboard | settings only – channel control is personal and runs via `/voice` or the panel |
| Channels/roles from config.yml | `channels.voice-lobby` (fallback for the lobby channel) |

## Purpose

- No more permanent "Gaming 1–10" channels: everyone gets their own room when needed.
- The owner can lock, set a limit, rename, kick or trust people.
- If the owner is gone, someone else in the channel can take over.

Works on the main server (`guildId`).

### Flow

1. A member joins the lobby channel.
2. Grumpy creates a voice channel with the name from `nameTemplate`, the default limit and default bitrate – in `categoryId`, otherwise in the lobby's category.
3. The member is moved and becomes the **owner**.
4. If `panelEnabled` is on, Grumpy posts a panel in the channel's text chat with the buttons **Lock**, **Unlock**, **Limit**, **Rename** and **Claim**.
5. When the channel is empty, Grumpy deletes it after `emptyDeleteSeconds` seconds. If someone comes back before that, it stays.

If someone already owns `maxChannelsPerUser` channels, joining the lobby moves them into their existing channel instead of creating a new one. After a bot restart Grumpy cleans up orphaned and empty channels.

## Setup

### In the dashboard

1. **Channels & roles**: set the lobby channel under **Voice lobby** (`channels.voice-lobby`) – or directly in the module.
2. **Modules → Voice channels**: set category, channel name, limit, bitrate, delete delay and panel.

### Via commands

1. Create a voice channel "➕ Create channel" and put its ID as `lobbyChannelId` into `configs/modules/voice.yml` (or use `/settings channel` for `voice-lobby`, see [Settings](GrumpySettings-EN)).
2. Run `/voice reload`.

> Grumpy needs "Manage Channels", "Move Members" and "Connect" in the category. Set `categoryId` so new channels inherit the category's permissions – otherwise they end up at the top without a category.

## Commands

All commands except `reload` only work while you are **in a voice channel created by Grumpy**.

| Command | Who may | What happens |
|---|---|---|
| `/voice rename name` | Channel owner | Renames the channel (1–100 characters). Because of Discord's limit (2 renames per 10 minutes) a 5-minute cooldown applies. |
| `/voice lock` | Channel owner | Locks the channel – only trusted users can still join. |
| `/voice unlock` | Channel owner | Unlocks the channel – anyone can join. |
| `/voice limit count` | Channel owner | Sets the user limit (0 = unlimited, max. 99). |
| `/voice kick user` | Channel owner | Kicks someone from the channel. |
| `/voice trust user` | Channel owner | Lets someone join even when the channel is locked (no bots). |
| `/voice untrust user` | Channel owner | Revokes the trust again. |
| `/voice transfer user` | Channel owner | Transfers ownership to someone who is in the channel (no bots). |
| `/voice claim` | Member in the channel | Takes over ownership – only if the current owner is no longer in the channel. |
| `/voice info` | Member in the channel | Shows owner, members, limit, lock, bitrate and trusted users. |
| `/voice reload` | Manage Server | Re-reads `voice.yml`. |

The panel buttons do the same as `/voice lock`, `/voice unlock`, `/voice limit`, `/voice rename` (each with a small form) and `/voice claim`.

## Settings

File: `configs/modules/voice.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Join-to-create active. |
| `lobbyChannelId` | `"0"` | Lobby channel: whoever joins it gets their own channel. `0` = `channels.voice-lobby` from `config.yml`. |
| `categoryId` | `"0"` | Category for new channels. `0` = the lobby channel's category. |
| `nameTemplate` | `🎮 %user%` | Channel name, max. 80 characters. Placeholders: `%user%` (username), `%user_id%`. |
| `defaultLimit` | `0` | Default user limit. 0 = unlimited, max. 99. |
| `emptyDeleteSeconds` | `30` | Delete empty channel after (seconds), 5–600. |
| `maxChannelsPerUser` | `1` | Channels per person at the same time, 1–5. |
| `defaultBitrate` | `64` | **Default bitrate (kbps)** (default bitrate in kbit/s), 8–384. Capped at the maximum of the server's boost level (without boost max. 96). |
| `panelEnabled` | `true` | Post a control panel with buttons in the channel chat. |

## Examples

### Scenario: squad channels for a game

```yaml
lobbyChannelId: "888888888888888888"   # "➕ Create squad"
categoryId: "999999999999999999"       # category "Squads"
nameTemplate: "⚔️ %user%'s squad"
defaultLimit: 4
emptyDeleteSeconds: 60
```

### Scenario: private conversation

1. Join the lobby → your own channel.
2. `/voice trust user:@Friend`, then `/voice lock`.
3. Only your friend can still join.

### Scenario: the owner has left

The owner left the channel, the group keeps playing. Someone in the channel clicks **Claim** (or `/voice claim`) and can control the channel again.

## Troubleshooting

**Nothing happens when joining the lobby** – wrong lobby ID (neither `lobbyChannelId` nor `channels.voice-lobby` set) or Grumpy lacks "Manage Channels" / "Move Members" in the category.

**"This is not a managed voice channel"** – `/voice` only works in channels Grumpy created itself.

**"Only the channel owner can use this command"** – ask the owner, or `/voice claim` once they have left the channel.

**Renaming hangs or reports a cooldown** – Discord only allows 2 renames per 10 minutes. Grumpy waits 5 minutes between renames; if Discord still throttles, the rename is applied later.

**New channels appear at the top without a category** – neither `categoryId` is set nor does the lobby have a category.

## See also

- [Radio](GrumpyMusic-EN)
- [Levels & XP](GrumpyLeveling-EN) – voice XP
- [Configuration](Configuration-EN)
- [Command reference](Command-Reference-EN)
