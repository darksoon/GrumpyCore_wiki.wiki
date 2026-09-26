# Starboard (`starboard`)

> 🇩🇪 [Deutsche Version](GrumpyStarboard)

Messages that collect enough ⭐ reactions are automatically copied to the starboard – a dedicated channel with your server's highlights.

| | |
|---|---|
| Addon toggle | `addons.starboard` in `config.yml` |
| Settings | `configs/modules/starboard.yml` (dashboard: Modules → Sternwand) |
| Dashboard | yes – Mitglieder & Moderation → Sternwand (ranking, stats, remove entries) |
| Channels/roles from config.yml | `channels.starboard` (fallback when `channelId` is empty) |

## Purpose

- When a message reaches the configured number of reactions with the starboard emoji, Grumpy posts it to the starboard (with a link to the original and a counter).
- The counter updates live. If it drops below the threshold or the original is deleted, the entry disappears again.
- **Privacy built in:** nothing from channels that `@everyone` cannot see is copied to a public starboard, and nothing from NSFW channels to a non-NSFW starboard.
- Stars from bots and (by default) the author's own star don't count.

## Setup

### In the dashboard

1. Select the main server → **Modules → Sternwand**.
2. Choose the **Starboard-Kanal** (or leave it empty and set the `starboard` channel under **Kanäle & Rollen**).
3. Adjust **Benötigte Reaktionen** (required reactions) and the emoji if needed, then save.

![Starboard with statistics and entries](images/dashboard/sternwand.webp)

*Sample data: Starboard with statistics and entries*

Under **Mitglieder & Moderation → Sternwand** you see the most-starred messages (period: all-time, 30 days, 7 days), entries, stars and top author. With "Manage Messages" you can remove an entry permanently there.

### Via command

1. Put the channel into `configs/modules/starboard.yml` → `channelId`, or set the `starboard` channel with `/settings channel`.
2. Grumpy needs "Send Messages", "Embed Links" and "Read Message History" in the starboard channel, and "Read Message History" in the source channels.

## Commands

| Command | Who | What happens |
|---|---|---|
| `/starboard top [timeframe] [limit]` | Everyone | Most-starred messages. `timeframe`: all-time (`all`) or this month (`month`, last 30 days). `limit` 1–25, default 10. |
| `/starboard stats [user]` | Everyone | Server stats (entries, stars) or stats of one member (entries, total stars, best entry). |
| `/starboard remove message-id` | "Manage Messages" | Permanently removes a message from the starboard. Use the ID of the **original** message, not the starboard post. New stars won't post it again. |

## Settings

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | **Starboard active**. |
| `channelId` | `""` | **Starboard channel**. Empty = `channels.starboard` from `config.yml`. Without a channel the starboard is inactive. |
| `emoji` | `⭐` | **Emoji** that counts as a star (Unicode emoji). |
| `threshold` | `3` | **Required reactions** (1–100) before a message goes to the starboard. |
| `ignoredChannels` | `[]` | **Ignored channels** – messages from there never go to the starboard. |
| `ignoreBots` | `true` | **Ignore bots** – bot messages and stars from bots don't count. |
| `selfStarAllowed` | `false` | **Eigene Sterne zählen** (count own stars) – on = starring your own message counts; off = the author's star on their own message isn't counted. |

Per entry Grumpy stores the source channel, original message, starboard post, star count and author.

## Examples

### Scenario: meme channel highlights

You only want to highlight the best memes, but no bot posts and nothing from the staff channel.

- `threshold: 5`
- `ignoredChannels`: add the staff channel
- `ignoreBots: true`

When a meme gets 5 ⭐, it appears on the starboard. If it drops to 4, the post is removed again.

### Scenario: remove an unsuitable entry

Someone starred an unsuitable message. Copy the ID of the original message and run `/starboard remove message-id:<ID>` – or remove the entry in the dashboard under **Sternwand**. The entry stays blocked.

## Troubleshooting

**Nothing appears on the starboard** – No channel set (`channelId` and `channels.starboard` empty), the source channel is in `ignoredChannels`, or the author starred their own message (doesn't count).

**Message from a private channel doesn't reach the starboard** – Intentional: content from non-public channels is not copied to a public starboard (same for NSFW).

**Another emoji doesn't count** – Only the emoji configured in `emoji` is counted.

## See also

- [Dashboard: Members & Moderation](Dashboard-Members-EN)
- [Configuration](Configuration-EN)
