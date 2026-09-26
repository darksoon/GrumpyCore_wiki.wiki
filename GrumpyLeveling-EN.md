# Levels & XP (`leveling`)

> 🇩🇪 [Deutsche Version](GrumpyLeveling)

Members earn XP for messages and time in voice channels, level up and automatically receive reward roles. Rank card, leaderboards (all time, week, month) and time-limited XP boosts are built in.

| | |
|---|---|
| Addon toggle | `addons.leveling` in `config.yml` |
| Settings | `configs/modules/leveling.yml` (dashboard: Modules → Level & XP) |
| Dashboard | yes – Members & moderation → Level & XP (leaderboard, adjust XP, XP boost, reward roles) |
| Channels/roles from config.yml | `channels.levelup` (fallback for the level-up channel) |

## Purpose

- **Reward activity:** people who chat or talk in voice level up.
- **Hand out roles automatically:** e.g. "Regular" from level 10.
- **Competition:** weekly and monthly leaderboards with a season wrap-up.
- **Events:** "double XP weekend" via `/xp boost`.

XP is only awarded on the main server (`guildId` from `config.yml`).

### How XP is calculated

- **Messages:** each message gives a random amount between `messageXp.min` and `messageXp.max` (default 15–25). After that a per-person cooldown applies (default 60 seconds) – spamming gets you nothing. Bots never earn XP.
- **Voice:** every minute gives `voiceXp.xpPerMinute` XP (default 2). Requirements: not server-muted/deafened, not self-deafened, and – as long as `voiceXp.soloAllowed` is off – at least two non-bots in the channel (anti-AFK).
- **Level formula** (MEE6-compatible): going from level *n* to *n+1* takes `5·n² + 50·n + 100` XP. Level 1 = 100 XP, level 2 = 255 XP total, level 5 = 1,075 XP total.
- **Multipliers** are multiplied together: channel multiplier × role multiplier × active XP boost.
  - **Channel:** exact channel match; `0` means "never any XP here", no matter which boost is running.
  - **Role:** if someone has several roles with a multiplier, only the **highest** counts (no stacking).
  - **Boost:** server-wide factor from `/xp boost` until it expires.

### Level-up

On level-up Grumpy posts the text from `levelUp.message` plus a level-up card (image). Where to:

1. `levelUp.channel` from `leveling.yml`, otherwise
2. `channels.levelup` from `config.yml`, otherwise
3. the channel the message was written in.

The value `dm` sends the message as a direct message instead.

## Setup

### In the dashboard

1. Open **Modules → Level & XP** (editable on the main server only, the settings are global).
2. Set XP range, cooldown, voice XP and level-up text. You see the rank card right there as a preview with your accent colour.
3. Under **Members & moderation → Level & XP** maintain reward roles, adjust individual members' XP or start an XP boost. **Giving** or **setting** XP on your own account is not possible there (except for the server owner) – someone else has to do it, otherwise you could grant yourself reward roles.

![“Level & XP” settings editor with rank card preview and help texts](images/dashboard/einstellungen-leveling.webp)

*Sample data: “Level & XP” settings editor with rank card preview and help texts*

### Via commands

1. Edit `configs/modules/leveling.yml` (created with defaults on first start).
2. Restart the bot or save the settings in the dashboard – dashboard changes apply immediately.
3. Use `/rank` to check that XP is coming in.

> **Important for reward roles:** Grumpy needs "Manage Roles", and its highest role must be **above** all reward roles.

## Commands

| Command | Who may | What happens |
|---|---|---|
| `/rank [user]` | Everyone | Shows the rank card (image) with level, XP bar and position – for you or another member. |
| `/leaderboard [timeframe] [page]` | Everyone | Leaderboard with paging buttons. `timeframe`: all time, this week, this month. |
| `/xp give user amount` | Manage Server | Gives 1 to 1,000,000 XP. Level and reward roles are updated. |
| `/xp take user amount` | Manage Server | Removes XP. If the level drops, Grumpy removes reward roles above the new level. |
| `/xp set user amount` | Manage Server | Sets total XP to a fixed value (0 to 100,000,000). |
| `/xp reset user` | Manage Server | Resets a member's XP to 0. |
| `/xp boost multiplier duration` | Manage Server | Starts a server-wide XP boost, e.g. `multiplier:2 duration:2d`. Factor 0.1–10. The announcement is public. |
| `/xp boost-status` | Manage Server | Shows the active boost and when it ends. |
| `/xp boost-stop` | Manage Server | Ends the boost early. |
| `/xp season-reset timeframe` | Manage Server | Posts the week's or month's top 10 as a "season wrap-up" and resets that leaderboard. Total XP is untouched. |

Durations: `30m`, `2h`, `1d` etc.

## Settings

File: `configs/modules/leveling.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Leveling active. Off = no XP, `/xp` replies "disabled". |
| `messageXp.enabled` | `true` | Award XP for messages. |
| `messageXp.min` | `15` | XP per message (min). 1–1000, must be ≤ maximum. |
| `messageXp.max` | `25` | XP per message (max). 1–1000. |
| `messageXp.cooldownSeconds` | `60` | **Wartezeit (Sekunden)** – waiting time (seconds) between two XP messages per person. 0–3600. |
| `messageXp.ignoredChannels` | `[]` | Channels without message XP. |
| `voiceXp.enabled` | `true` | XP for time in voice channels. |
| `voiceXp.xpPerMinute` | `2` | **XP pro Minute im Sprachkanal** (XP per minute in voice). 0 effectively disables voice XP. No XP while server-muted/deafened or self-deafened; only self-muted still counts. |
| `voiceXp.excludedChannels` | `[]` | Excluded voice channels (e.g. AFK channel). |
| `voiceXp.soloAllowed` | `false` | Earn XP even when alone in the channel. Off = at least two non-bots required. |
| `levelUp.channel` | `""` | Level-up channel. Empty = `channels.levelup` or the message's channel, `dm` = direct message, otherwise a channel ID. |
| `levelUp.message` | `🎉 {user} hat **Level {level}** erreicht!` | Level-up text, max. 500 characters. Placeholders: `{user}`, `{level}`, `{xp}`. |
| `roleRewards[].level` | – | Level from which the reward role is granted. |
| `roleRewards[].roleId` | – | The reward role. |
| `stackRoles` | `true` | **Rollen stapeln** (stack roles). On = earlier reward roles are kept when levelling up. Off = only the highest earned role stays, lower ones are removed. |
| `roleMultipliers[].roleId` | – | Role with an XP multiplier (e.g. server boosters). |
| `roleMultipliers[].multiplier` | – | Factor 0–10 (1 = normal, 2 = double). With several roles the highest counts. |
| `channelMultipliers[].channelId` | – | Channel with its own multiplier. |
| `channelMultipliers[].multiplier` | – | Factor 0–10. `0` = never XP in this channel. |
| `accentColor` | `#5865F2` | Rank card colour (XP bar), format `#RRGGBB`. |

## Examples

### Scenario: reward roles for regulars

```yaml
roleRewards:
  - level: 5
    roleId: "111111111111111111"   # "Newcomer+"
  - level: 20
    roleId: "222222222222222222"   # "Regular"
stackRoles: false
```

With `stackRoles: false`, someone at level 20 only keeps "Regular"; "Newcomer+" is removed.

### Scenario: double XP weekend

```
/xp boost multiplier:2 duration:2d
```

Grumpy announces the boost publicly. `/xp boost-status` shows the remaining time, `/xp boost-stop` ends it early.

### Scenario: no XP in the spam channel, bonus in the support channel

```yaml
channelMultipliers:
  - channelId: "333333333333333333"   # #memes
    multiplier: 0
  - channelId: "444444444444444444"   # #help
    multiplier: 1.5
```

### Scenario: closing the monthly leaderboard

At the end of the month run `/xp season-reset timeframe:Monat` (month): Grumpy posts the top 10 with medals and restarts the monthly ranking.

## Troubleshooting

**Reward role is not granted** – Grumpy lacks "Manage Roles", or the role is above Grumpy's highest role. Drag the role below Grumpy's role in the server settings. In addition, Grumpy checks before every grant and never hands out a role that has meanwhile gained staff permissions or grants dashboard access, nor a role managed by an integration.

**The dashboard refuses to add a reward role** – new reward roles must be below your own highest role. Roles with staff permissions (e.g. Administrator, Ban, Manage Roles) may only be added by administrators. Reward roles are also global and can only be changed on the main server.

**No voice XP** – alone in a channel you only get XP with `voiceXp.soloAllowed: true`. Self-deafened or server-muted doesn't count. Also check `voiceXp.excludedChannels` and channel multipliers set to `0`.

**Level-up messages go to the wrong channel** – mind the order: `levelUp.channel` beats `channels.levelup`. Both empty = the message's channel.

**`/xp boost` says the duration is invalid** – use a format like `30m`, `2h`, `1d`.

## See also

- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Self-assignable roles](GrumpyReactionRoles-EN)
- [Configuration](Configuration-EN)
- [Command reference](Command-Reference-EN)
