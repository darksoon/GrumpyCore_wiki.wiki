# Moderation (`mod`)

> 🇩🇪 [Deutsche Version](GrumpyMod)

Warnings with case IDs, kick, ban, tempban, timeout, automatic escalation, AutoMod, anti-nuke, member reports via `/report` and a complete mod log – all in one module.

| | |
|---|---|
| Addon toggle | `addons.mod` in `config.yml` |
| Settings | `configs/modules/mod.yml` (dashboard: Modules → Moderation) |
| Dashboard | yes – settings under **Modules → Moderation**, cases and mod actions under **Manage → Case history** |
| Channels/roles from config.yml | `channels.mod-log` (mod log, server audit, message log), `channels.staff` (reports), `channels.alert` + `roles.alert-ping` (anti-nuke), `roles.support` (report buttons) |

## Purpose

- **Manual moderation:** `/mod warn`, `/mod kick`, `/mod ban`, `/mod tempban`, `/mod mute` etc. Every action gets a case ID (`P-123`) and lands in the mod log.
- **Escalation:** from a certain number of active warnings, a timeout, kick or ban follows automatically.
- **AutoMod:** spam, mention floods, advertising/invites, phishing links (incl. URLhaus), caps, repeated messages and a word filter.
- **Anti-nuke:** detects mass deletion of channels/roles and mass bans, alerts the team and strips the offender's roles.
- **Reports:** members report via `/report`, the team reacts with buttons directly on the report embed.
- **Logs:** mod log, server audit logger (channels, roles, members, invites, webhooks, emojis) and message log (edits and deletions with content).

AutoMod, anti-nuke and the logs only run on the **main server** (`guildId` in `config.yml`).

## Setup

### In the dashboard

1. **Channels & roles:** set `mod-log` (required for all logs). For reports set `staff`, for anti-nuke `alert` and optionally the `alert-ping` role. Roles that may handle reports go into `support`.
2. **Modules → Moderation:** configure AutoMod filters, escalation, reports and the message log. Changes apply immediately, no restart needed.
3. **Manage → Case history:** look up a user's cases, lift warnings and run mod actions (warn, timeout, kick, ban, tempban) – with the same permission and hierarchy checks as the slash commands. See [Members & moderation](Dashboard-Members-EN).

![“Moderationsaktion ausführen” dialog with a timeout](images/dashboard/faelle-aktion.webp)

*Sample data: “Moderationsaktion ausführen” dialog with a timeout*

### Via commands

1. Set channels with `/settings channel` (see [Settings](GrumpySettings-EN)) or directly in `config.yml`.
2. Edit `configs/modules/mod.yml` and reload it with `/mod reload`.

## Commands

Default Discord permission: **Moderate Members**. Some subcommands additionally need a stronger permission – Grumpy checks that itself on every run, even if the server's integration settings say otherwise.

| Command | Who may use it | What happens |
|---|---|---|
| `/mod warn user reason` | Moderate Members | Warning with case ID, mod log entry, then escalation check |
| `/mod kick user [reason]` | Kick Members | Kicks the member |
| `/mod ban user [reason] [delete-days]` | Ban Members | Permanent ban; `delete-days` (0–7) deletes messages from the last days |
| `/mod tempban user duration [reason] [delete-days]` | Ban Members | Temporary ban (max. 365 days), automatic unban when it expires |
| `/mod mute user duration [reason]` | Moderate Members | Discord timeout (max. 28 days) |
| `/mod unmute user` | Moderate Members | Removes the timeout and closes open mute cases |
| `/mod unban user-id [reason]` | Ban Members | Unbans by user ID and closes open ban cases |
| `/mod unwarn id` | Moderate Members | Lifts an active warning (case ID without `P-`) |
| `/mod history user` | Moderate Members | Shows all cases of a member (🟢 active, ⚫ inactive) |
| `/mod note user note` | Moderate Members | Internal note without punishment and without DM; does not count toward escalation |
| `/mod softban user [reason] [delete-days]` | Ban Members | Ban + immediate unban: acts like a kick and deletes messages (default: 1 day) |
| `/mod clear count` | Manage Messages | Deletes the last 1–100 messages in the channel (only younger than 14 days) |
| `/mod purge scan [user] [bots] [contains] [attachments]` | Manage Messages | Scans the last 1–200 messages and deletes only matching ones |
| `/mod slowmode seconds [channel]` | Manage Channels (in the target channel) | Sets slowmode (0 = off, max. 21600 s) |
| `/mod nuke` | Manage Channels | Resets the current channel (clone + delete the original), with confirmation |
| `/mod reload` | Manage Server | Reloads `mod.yml` |
| `/mod modlog-search [user] [moderator] [type] [days]` | Moderate Members | Searches the case history, shows up to 25 results |
| `/mod modlog-export [user] [type] [days]` | Moderate Members | Exports the case history as a CSV file |
| `/report user reason [proof]` | Everyone | Reports a member to the team, optionally with an evidence attachment |

**Durations** (`duration`): `30m`, `2h`, `1d12h`, `90s` – units `s`, `m`, `h`, `d`. A plain number counts as minutes.

**Role hierarchy:** you can only act on members whose highest role is below yours (the server owner is exempt), and only if Grumpy's role is above the target as well. You cannot punish yourself, bots or the owner.

### Report buttons

A report appears as an embed with buttons. Members with **Moderate Members** or a role from `roles.support` may click them. Hard actions additionally require the matching permission:

| Button | Additionally required | Effect |
|---|---|---|
| Deny | – | Marks the report as handled |
| Warn | – | Warning (escalation only up to your own permissions) |
| Timeout | Moderate Members | 10-minute timeout |
| Kick | Kick Members | Kick |
| Ban | Ban Members | Ban |

### `/mod nuke` in detail

- Only in normal text channels. Protected are channels from `config.yml` (`channels.*`), Community-required channels, the report channel and channels with panels, tickets, giveaways etc. in the database – Grumpy refuses to nuke those.
- You confirm with a button within 30 seconds.
- References to the old channel (feeds, reminders, watches …) are moved to the new channel; the mod log names you as the initiator.
- After the nuke Grumpy posts an embed, optionally with the image from `nuke.gifUrl`.

## Settings

File `configs/modules/mod.yml`. Possible values for **action** (`action`): `warn`, `delete` (delete only), `timeout`, `nothing` (log only).

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Moderation active – turns AutoMod off when `false` |
| `reportChannelId` | `"0"` | Report channel. Order for reports: `channels.staff` → `reportChannelId` → `channels.mod-log` |
| `whitelistRoleIds` | `[]` | Exempt roles – AutoMod ignores members with these roles |
| `whitelistChannelIds` | `[]` | Exempt channels – AutoMod does not act here (threads inherit from their parent) |
| `escalation[].threshold` | 3 / 5 / 7 | From warnings – the step applies from this many **active** warnings |
| `escalation[].action` | `mute` / `kick` / `ban` | Punishment: `mute`, `kick` or `ban` |
| `escalation[].durationMinutes` | `60` (for `mute`) | **Timeout-Dauer (Minuten)** (timeout duration) – only for the `mute` (timeout) action: 1–40320 (at most 28 days, Discord's limit). Ignored for `kick` and `ban` – an escalation ban is always permanent. |
| `autoMod.antiSpam.enabled` | `true` | Spam protection active |
| `autoMod.antiSpam.messages` | `5` | Messages – this many messages within the window trigger |
| `autoMod.antiSpam.windowSeconds` | `5` | Time window (seconds) |
| `autoMod.antiSpam.action` | `warn` | Action |
| `autoMod.antiSpam.timeoutMinutes` | `5` | Timeout (minutes) when action is `timeout` |
| `autoMod.antiSpam.deleteMessages` | `true` | Delete the message |
| `autoMod.antiFlood.enabled` | `true` | Mention flood protection active |
| `autoMod.antiFlood.maxMentions` | `5` | Max. mentions per message |
| `autoMod.antiFlood.action` | `warn` | Action |
| `autoMod.antiFlood.timeoutMinutes` | `10` | Timeout (minutes) |
| `autoMod.antiFlood.deleteMessages` | `true` | Delete the message |
| `autoMod.antiAd.enabled` | `true` | Advertising & invites filter active |
| `autoMod.antiAd.blockInvites` | `true` | Block Discord invites |
| `autoMod.antiAd.blockAllLinks` | `false` | Block all links (except allowed domains) |
| `autoMod.antiAd.allowedDomains` | `[]` | Allowed domains, e.g. `youtube.com`, `twitch.tv` |
| `autoMod.antiAd.action` | `warn` | Action |
| `autoMod.antiAd.deleteMessages` | `true` | Delete the message |
| `autoMod.antiPhishing.enabled` | `true` | Anti-phishing active |
| `autoMod.antiPhishing.useBuiltinHeuristics` | `true` | Built-in detection – fake Discord/Steam/Nitro domains and suspicious TLDs combined with bait words |
| `autoMod.antiPhishing.useUrlhaus` | `true` | Use the URLhaus list – public list of active malicious links (abuse.ch), refreshed hourly, no API key needed |
| `autoMod.antiPhishing.customBlocklist` | `[]` | Custom blocklist (domains) – always blocked |
| `autoMod.antiPhishing.allowlist` | `[]` | Allowed domains – never treated as phishing (incl. subdomains). Official Discord/Steam domains are built in |
| `autoMod.antiPhishing.action` | `timeout` | Action |
| `autoMod.antiPhishing.timeoutMinutes` | `60` | Timeout (minutes) |
| `autoMod.antiPhishing.deleteMessages` | `true` | Delete the message |
| `autoMod.antiCaps.enabled` | `true` | Caps filter active |
| `autoMod.antiCaps.threshold` | `0.7` | Share of capital letters (0.1–1; 0.7 = from 70 %) |
| `autoMod.antiCaps.minLength` | `10` | From message length (characters) |
| `autoMod.antiCaps.action` | `delete` | Action |
| `autoMod.antiCaps.deleteMessages` | `true` | Delete the message |
| `autoMod.antiRepeat.enabled` | `true` | Repeat filter active |
| `autoMod.antiRepeat.repeats` | `3` | Identical messages within the window |
| `autoMod.antiRepeat.windowSeconds` | `60` | Time window (seconds) |
| `autoMod.antiRepeat.action` | `warn` | Action |
| `autoMod.antiRepeat.deleteMessages` | `true` | Delete the message |
| `autoMod.wordFilter.enabled` | `false` | Word filter active |
| `autoMod.wordFilter.words` | `[]` | Blocked words |
| `autoMod.wordFilter.substring` | `false` | Match word parts too – off = whole words only |
| `autoMod.wordFilter.action` | `warn` | Action |
| `autoMod.wordFilter.deleteMessages` | `true` | Delete the message |
| `report.enabled` | `true` | `/report` active |
| `report.cooldownSeconds` | `60` | **Wartezeit (Sekunden)** – waiting time (seconds) between two reports by the same person |
| `report.dailyLimit` | `10` | Reports per day and person (0 = unlimited) |
| `messageLog.enabled` | `true` | Message log active |
| `messageLog.logEdits` | `true` | Log edits (old and new text) |
| `messageLog.logDeletes` | `true` | Log deletions (with content) |
| `messageLog.ignoreBots` | `true` | Ignore bots |
| `messageLog.ignoreChannelIds` | `[]` | Ignored channels (threads inherit from their parent) |
| `messageLog.ignoreCategoryIds` | `[]` | Ignored categories |
| `nuke.gifUrl` | `""` | GIF after the nuke (URL) – empty = no image |

Without custom escalation entries the shipped ladder applies: **3** active warnings → 60 min timeout, **5** → kick, **7** → ban. The highest matching step always wins.

### How AutoMod works

- Text and announcement channels, threads and text-in-voice are checked. Edited messages are checked again (without spam/repeat counting).
- Order: anti-phishing first, then advertising, mention flood, caps, word filter, repeats, spam. The first hit decides.
- AutoMod warnings count toward escalation and are escalated without a cap; for manual warnings Grumpy applies at most the step the warning moderator could perform themselves.
- Bots, exempt roles and exempt channels are never checked.

### Anti-nuke

Counts per offender within a 10-second window: **3** deleted channels, **3** deleted roles or **5** bans. When a limit is reached, Grumpy sends an alert to `channels.alert` (pinging `roles.alert-ping`) and strips the offender's roles (not for the server owner). Bans and nukes through Grumpy's own commands also count for the moderator who triggers them.

### Logs in the mod log

- **Mod log:** every mod action with case ID, moderator and reason.
- **Server audit:** channels and roles (created, changed, deleted), role changes on members, kicks, bans/unbans, nicknames, name and avatar changes, invites, webhooks and emojis.
- **Message log:** edited and deleted messages with content, bulk deletions too. The mod log channel itself and ticket channels are never logged.

## Examples

### Scenario: a repeated rule violation

1. `/mod warn user:@Max reason:Spam in #general` – Max gets case `P-41`, the mod log shows the entry.
2. Max continues: after the third active warning escalation kicks in automatically (60 min timeout).
3. `/mod history user:@Max` shows all cases with status.
4. If a warning was wrong: `/mod unwarn id:41` – it no longer counts toward escalation.

### Scenario: observation without punishment

`/mod note user:@Max note:Looks like an alt of @Moritz` – shows up in `/mod history`, Max doesn't notice anything.

### Scenario: cleaning up a spam wave

- One user only: `/mod purge scan:200 user:@Spammer`
- Specific text only: `/mod purge scan:100 contains:discord.gg`
- Empty the whole channel (including messages older than 14 days): `/mod nuke` and confirm.
- Slow things down afterwards: `/mod slowmode seconds:30`.

### Scenario: a time-limited ban

`/mod tempban user:@Troll duration:3d reason:Insults` – after three days Grumpy unbans automatically (checked every minute). A later permanent ban via `/mod ban` supersedes the tempban so no automatic unban follows.

### Scenario: handling a report

1. A member uses `/report user:@X reason:Insulting people in voice proof:<screenshot>`.
2. The report embed appears in the team channel. A supporter clicks **Warn**, a moderator **Timeout** if needed.
3. The buttons are then disabled and show who did what.

### Scenario: analysing the case history

`/mod modlog-search moderator:@Anna type:ban days:30` shows Anna's bans of the last 30 days; `/mod modlog-export type:warn days:90` gives you a CSV for analysis.

## Troubleshooting

**"Hierarchy" error on `/mod kick`/`ban`** – your highest role or Grumpy's is not above the target's role. Move Grumpy's role up in the server settings.

**"You are missing the permission …" although the command is visible** – `/mod` is visible to everyone with Moderate Members. Kick, ban, nuke, clear/purge and reload check additional permissions (see table).

**Escalation doesn't trigger** – only active warnings count; lifted ones (`/mod unwarn`) and notes don't. For manual warnings a step above your own permission is skipped (e.g. ban without Ban Members).

**AutoMod does nothing** – it only runs on the main server. Check `enabled`, the individual filter, exempt roles/channels and whether Grumpy may manage messages in that channel.

**A legitimate link is deleted as phishing** – add the domain to `autoMod.antiPhishing.allowlist`.

**`/mod clear` doesn't delete everything** – Discord only allows bulk deletion of messages younger than 14 days. For older ones: `/mod nuke`.

**`/mod nuke` is refused** – the channel is protected (listed in `config.yml`, Community channel, report channel or linked to panels/tickets). That's intentional.

**Reports don't arrive** – none of `channels.staff`, `reportChannelId` or `channels.mod-log` is set, or Grumpy can't write there.

**Nothing in the mod log** – `channels.mod-log` is missing or Grumpy has no write access there. For the server audit Grumpy also needs "View Audit Log".

## See also

- [Welcome & verification](GrumpyWelcome-EN) – raid protection and CAPTCHA
- [Temporary roles](GrumpyTempRoles-EN)
- [Permission model](Permissions-EN) · [Protection features](Security-EN)
- [Members & moderation in the dashboard](Dashboard-Members-EN)
