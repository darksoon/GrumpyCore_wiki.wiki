# Command reference

> 🇩🇪 [Deutsche Version](Command-Reference)

All of Grumpy's slash commands (as of 2.2.1), grouped like the sidebar. Details, options and examples are on each module page.

“Who may” names the Discord permission Grumpy requires. Server admins can restrict command visibility further under **Server Settings → Integrations → Grumpy**; Grumpy's own checks still apply. See the [permission model](Permissions-EN).

Commands of a disabled module (`addons.<module>: false`) are not registered. [News](GrumpyNews-EN) works without a slash command, via DM.

## General

| Command | Who may | What happens |
|---|---|---|
| `/ping` | Everyone | Shows the bot latency (only visible to you). |
| `/botstatus` | Manage Server | Shows latency, uptime, memory, active modules and key figures (tickets, cases, XP, suggestions, polls, starboard) – only visible to you. |

## Moderation & security

### [Moderation](GrumpyMod-EN)

| Command | Who may | What happens |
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

### [Welcome](GrumpyWelcome-EN)

| Command | Who may | What happens |
|---|---|---|
| `/welcome preview` | Manage Server | Shows you the welcome (banner or embed) as if you had just joined |
| `/welcome preview-leave` | Manage Server | Shows a random leave message with your name |
| `/welcome preview-verify` | Manage Server | Shows the verification panel with its button without posting it |
| `/welcome preview-captcha` | Manage Server | Shows a sample image CAPTCHA with its solution (image mode only) |
| `/welcome setup-verify` | Manage Server | Posts the verification panel into `channels.verify` |
| `/welcome force-verify user` | Manage Server | Verifies a member immediately without CAPTCHA |
| `/welcome reset user` | Manage Server | Resets a member's running CAPTCHA session and cooldown |
| `/welcome clear-lockdown` | Manage Server | Ends a raid lockdown early |
| `/welcome set-channel feature channel` | Manage Server | Sets the verification log (`feature: Verify log` → `verification.logChannelId`) |
| `/welcome toggle feature enabled` | Manage Server | Turns welcome (`join`), leave (`leave`) or verification (`verification`) on/off |
| `/welcome show` | Manage Server | Shows a summary of the current settings |
| `/welcome reload` | Manage Server | Reloads `welcome.yml` |

## Community & engagement

### [Levels & XP](GrumpyLeveling-EN)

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

### [Self-assignable roles](GrumpyReactionRoles-EN)

| Command | Who may | What happens |
|---|---|---|
| `/reactionrole panel create channel title [description] [color]` | Manage Roles | Creates a new panel (not posted yet). Colour as `#RRGGBB`, otherwise `defaultColor`. |
| `/reactionrole panel edit panel-id [title] [description] [color]` | Manage Roles | Changes title, description or colour. Post again afterwards. |
| `/reactionrole panel delete panel-id` | Manage Roles | Deletes the panel including its Discord message. |
| `/reactionrole panel deploy panel-id` | Manage Roles | Posts the panel or updates the existing message. |
| `/reactionrole panel list` | Manage Roles | All panels with channel and status (posted / not posted). |
| `/reactionrole panel info panel-id` | Manage Roles | Details: groups, roles, max. selection, required role. |
| `/reactionrole group add panel-id style [label] [max] [required-role] [placeholder]` | Manage Roles | Adds a group. `style`: buttons or dropdown. `max` 0–25. |
| `/reactionrole group remove panel-id group-id` | Manage Roles | Removes the group with all its roles. |
| `/reactionrole role add panel-id group-id role [label] [emoji] [description] [style]` | Manage Roles | Adds a role. `label` max. 80 characters, `description` max. 100 (dropdown only), `style` = button colour. |
| `/reactionrole role remove panel-id group-id role` | Manage Roles | Removes the role from the group. |

### [Suggestions](GrumpySuggestions-EN)

| Command | Who may | What happens |
|---|---|---|
| `/suggestion submit text` | Everyone | Submits a suggestion. Length between `minLength` and `maxLength`, then the cooldown applies. Ephemeral reply with the number. |
| `/suggestion status id status [note]` | "Manage Server" or one of the `staffRoles` | Sets the status (Pending, Approved, Denied, In progress, Implemented), updates the embed and DMs the author (if `dmOnStatusChange` is on). Note max. 300 characters. |
| `/suggestion list [status]` | Everyone | Shows the latest 15 suggestions, optionally filtered by status (ephemeral). |
| `/suggestion top [limit]` | Everyone | Ranking by votes (👍 minus 👎), read live from the reactions. Only the 50 newest suggestions are considered; `limit` 1–25, default 10. |

### [Polls](GrumpyPolls-EN)

| Command | Who may | What happens |
|---|---|---|
| `/poll create question option1 option2 [option3 … option10] [channel] [duration]` | "Manage Messages" (and send permission in the target channel) | Posts the poll in the current or given channel. Question max. 256, answers max. 80 characters. `duration` in hours (0–168); 0 or empty = the configured maximum, unlimited if there is no maximum. |
| `/poll end message-id` | "Manage Messages" | Ends the poll immediately (message ID of the poll message) and shows the result. |

### [Starboard](GrumpyStarboard-EN)

| Command | Who may | What happens |
|---|---|---|
| `/starboard top [timeframe] [limit]` | Everyone | Most-starred messages. `timeframe`: all-time (`all`) or this month (`month`, last 30 days). `limit` 1–25, default 10. |
| `/starboard stats [user]` | Everyone | Server stats (entries, stars) or stats of one member (entries, total stars, best entry). |
| `/starboard remove message-id` | "Manage Messages" | Permanently removes a message from the starboard. Use the ID of the **original** message, not the starboard post. New stars won't post it again. |

### [Giveaways](GrumpyGiveaways-EN)

| Command | Who may | What happens |
|---|---|---|
| `/giveaway start duration prize [winners] [required-role] [channel]` | "Manage Server" (and send permission in the target channel) | Starts the giveaway. `duration` e.g. `30m`, `1h`, `3d`, `1d12h` (plain number = minutes, max. 366 days). `winners` 1–20, default 1. `required-role`: only members with this role can enter. `channel`: text or announcement channel, default is the current one. |
| `/giveaway end id` | "Manage Server" | Ends a running giveaway immediately and draws the winners. `id` via autocomplete (prize). |
| `/giveaway reroll id` | "Manage Server" | Draws new winners for an ended giveaway. Autocomplete shows the most recently ended ones. |
| `/giveaway list` | "Manage Server" | Lists running giveaways with channel, remaining time and short ID (ephemeral). |

### [Events](GrumpyEvents-EN)

| Command | Who may | What happens |
|---|---|---|
| `/event create title in [description] [max-participants] [channel]` | "Manage Server" (and send permission in the target channel) | Creates the event. `in` = time until start, e.g. `2h`, `3d`, `1d12h` (plain number = minutes). Title max. 256, description max. 1000 characters. `max-participants` 1–1000, empty = unlimited. |
| `/event list` | "Manage Server" (default permission) | Lists upcoming events with number, channel and start time (ephemeral). |
| `/event cancel id` | Event host or "Manage Server" | Cancels the event and deletes its message. `id` via autocomplete. |

### [Birthdays](GrumpyBirthdays-EN)

| Command | Who may | What happens |
|---|---|---|
| `/birthday set date` | Everyone | Saves your birthday. Format `DD.MM`, e.g. `24.12` (also `24-12` or `24/12`). Overwrites an earlier entry. |
| `/birthday remove` | Everyone | Deletes your own entry. |
| `/birthday upcoming` | Everyone | Birthdays in the next 30 days (ephemeral). |
| `/birthday reload` | "Manage Server" | Reloads `birthdays.yml`. |

### [Invites](GrumpyInvites-EN)

| Command | Who may | What happens |
|---|---|---|
| `/invites stats [user]` | Everyone | Stats for you or a member: total, regular, bonus, left again, suspicious. |
| `/invites leaderboard [limit]` | Everyone | Top inviters by total (default 10, max. 25). |
| `/invites bonus user amount` | Manage Server | Credit (positive) or remove (negative) bonus invites, max. ±10,000, not 0. Re-checks reward roles afterwards. |
| `/invites reload` | Manage Server | Re-reads `invites.yml`. |

### [Voice channels](GrumpyVoice-EN)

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

### [Radio](GrumpyMusic-EN)

| Command | Who may | What happens |
|---|---|---|
| `/radio start station` | Everyone (in a voice channel) | Starts the station in your voice channel. If Grumpy is already playing in another channel, only "Manage Server" may pull it over. |
| `/radio stop` | Listeners in the same channel or Manage Server | Stops the radio. The **permanent radio** can only be stopped with "Manage Server". |
| `/radio info` | Everyone | Shows the current station. |
| `/radio list` | Everyone | Lists all stations with ID and description. |
| `/radio reload` | Manage Server | Re-reads `music.yml`. |
| `/radio passive enable channel station` | Manage Server | Sets up the permanent radio in a voice channel, saves it in `music.yml` and starts it. A running interactive session is ended. |
| `/radio passive disable` | Manage Server | Turns the permanent radio off (also in `music.yml`). |
| `/radio passive status` | Manage Server | Shows whether the permanent radio is active, its state (playing, paused, buffering, idle), channel, station and pause behaviour. |

## Support

### [Tickets](GrumpyTickets-EN)

| Command | Who may | What happens |
|---|---|---|
| `/tickets setup-panel panel-id` | Manage Server | Posts the panel into its channel (without its own channel: `channels.support`). |
| `/tickets list-panels` | Manage Server | Lists all panels with status, channel, number of categories and layout. |
| `/tickets show` | Manage Server | Shows the current settings (log/transcript channel, naming scheme, transcripts, panels). |
| `/tickets set-channel feature:transcript channel` | Manage Server | Sets `transcriptChannelId` in `tickets.yml`. The log channel comes from `config.yml`. |
| `/tickets history user` | Manage Server | A member's ticket history (open/closed, category, timestamps). |
| `/tickets force-close id [reason]` | Manage Server | Closes a ticket by number from anywhere – with transcript. If the channel is already gone, it is only closed in the database. |
| `/tickets reopen id` | Manage Server | Reopens a closed ticket in a new channel (`ticket-<no>-reopened`). |
| `/tickets stats [days]` | Manage Server | Statistics: total/open/closed, avg. rating, avg. time to claim and to close, per category. Without `days` = all time. |
| `/tickets reload` | Manage Server | Reloads `tickets.yml` and restarts the auto-close runner with the new values. |
| `/ticket close [reason]` | Creator or team role of the category | Closes the ticket: transcript, log, rating, the channel is deleted shortly after. |
| `/ticket claim` | Team role of the category | Claims the ticket (only if the category is claimable). |
| `/ticket unclaim` | Whoever claimed it | Releases the ticket. |
| `/ticket info` | Everyone in the ticket | Creator, category, status, claim, opening time and form answers. |
| `/ticket transfer category` | Team role of the category | Moves the ticket to another category **of the same panel** (category ID from `tickets.yml`). |

### [Help](GrumpyHelp-EN)

| Command | Who may | What happens |
|---|---|---|
| `/help show` | Everyone | Shows the help hub privately (only visible to you). |
| `/help module name` | Everyone | Command list of one module (autocomplete, enabled modules only). Team commands only with moderation permissions. |
| `/help redeploy` | Manage Server | Posts the hub again in `channels.help`. The old message is deleted only once the new one is live. |
| `/help reload` | Manage Server | Reloads `help.yml` and updates the existing hub. |

## Notifications & feeds

### [Announcements](GrumpyAnnouncements-EN)

| Command | Who may | What happens |
|---|---|---|
| `/announce create` | Manage Server | Schedules an announcement. Options: `channel` (text or announcement channel, required), `in` (first send from now, e.g. `30m`, `2h`, `1d`, required), `message` (max. 1800 characters, required), `recurring` (One-time only / Daily / Weekly / Monthly, default: one-time), `ping-role` (optional). |
| `/announce list` | Manage Server | Lists all active announcements with ID, channel, next date, repetition and the start of the text (only visible to you). |
| `/announce cancel` | Manage Server | Cancels the announcement with the given `id` (autocomplete suggests active announcements). |

### [RSS](GrumpyRss-EN)

| Command | Who may | What happens |
|---|---|---|
| `/rss add` | Manage Server | Subscribes to a feed. Options: `url` (RSS/Atom, required), `channel` (text or announcement channel, default: current channel), `ping-role` (optional). The reply contains the feed ID. |
| `/rss remove` | Manage Server | Removes the subscription with the given `id` (see `/rss list`). |
| `/rss list` | Manage Server | Lists all feeds of the server with ID, channel, URL and ping role. |

### [YouTube](GrumpyYoutube-EN)

| Command | Who may | What happens |
|---|---|---|
| `/youtube add` | Manage Server | Watches a channel. Options: `channel-id` (UC…, required; a `youtube.com/channel/…` link works too), `channel` (target channel, default: current channel), `ping-role` (optional), `label` (display name, optional, max. 100 characters). |
| `/youtube remove` | Manage Server | Stops the watch with the given `id` (see `/youtube list`). |
| `/youtube list` | Manage Server | Lists all watched channels with ID, target channel, display name, channel ID and ping role. |

### [Twitch](GrumpyTwitch-EN)

| Command | Who may | What happens |
|---|---|---|
| `/twitch add` | Manage Server | Watches a streamer. Options: `login` (Twitch name, 3–25 characters; a `twitch.tv/…` link works too, required), `channel` (target channel, default: current channel), `ping-role` (optional). If credentials are missing, the watch is still saved and a hint is shown. |
| `/twitch remove` | Manage Server | Stops the watch with the given `id` (see `/twitch list`). |
| `/twitch list` | Manage Server | Lists all watches with ID, name, target channel, ping role; 🔴 = currently live. |

### [Reminders](GrumpyReminders-EN)

| Command | Who may | What happens |
|---|---|---|
| `/remind add` | Everyone | Creates a reminder. Options: `in` (duration, e.g. `30m`, `2h`, `1d12h`, required, max. 1 year), `message` (text, max. 500 characters, required). Reply (only for you) with ID `R-…` and time. |
| `/remind list` | Everyone | Shows your pending reminders with ID `R-…`, time and start of the text (only for you). |
| `/remind cancel` | Everyone (own only) | Deletes your reminder with the given `id` (number without `R-`). |

## Server tools

### [Settings](GrumpySettings-EN)

| Command | Who may | What happens |
|---|---|---|
| `/settings addon module enabled` | Administrator | Turns `addons.<module>` on or off (autocomplete for the module name). **Takes effect only after a bot restart.** |
| `/settings channel key channel` | Administrator | Sets `channels.<key>` to the chosen channel. Takes effect **immediately**. |
| `/settings show` | Administrator | Shows all addon toggles with 🟢/🔴. |

### [Custom commands](GrumpyCommands-EN)

| Command | Who may | What happens |
|---|---|---|
| `/cmd name` | Everyone (or only the allowed role) | Runs a custom command. Autocomplete only shows commands you may use. |
| `/cc add name type response [description] [allowed-role]` | Manage Server | Creates a command. `type`: `text`, `embed` (JSON) or `role-toggle` (which additionally needs "Manage Roles"). |
| `/cc edit name [response] [description] [allowed-role] [clear-permissions]` | Manage Server | Changes response, description or role restriction. `clear-permissions:true` removes the restriction (not together with `allowed-role`). |
| `/cc delete name` | Manage Server | Deletes the command. |
| `/cc list` | Everyone | Lists the commands. Role-restricted ones are only shown to those who may use them (admins see all). |
| `/cc info name` | Everyone (same visibility rule) | Type, uses, creator, description. |

### [Triggers](GrumpyTriggers-EN)

| Command | Who may | What happens |
|---|---|---|
| `/trigger add keyword match-type type response` | Manage Server | Creates a trigger. `match-type`: `contains` or `exact`; `type`: `text` or `embed` (JSON). |
| `/trigger remove keyword` | Manage Server | Deletes the trigger (autocomplete). |
| `/trigger list` | Everyone | Lists all triggers. |
| `/trigger info keyword` | Everyone | Details: keyword, match type, type, response, uses. |

### [Embed builder](GrumpyEmbed-EN)

| Command | Who may | What happens |
|---|---|---|
| `/embed build` | Manage Server | Starts an empty builder (discards an older, unsent draft). |
| `/embed from-json json` | Manage Server | Starts the builder with existing embed JSON (validated before it is accepted). |

### [Temporary roles](GrumpyTempRoles-EN)

| Command | Who may | What happens |
|---|---|---|
| `/temprole add user role duration [reason]` | Manage Roles | Grants the role for the given duration. If a temporary assignment of the same role is already running it is **extended** (new end = now + duration). |
| `/temprole list [user]` | Manage Roles | Running temporary roles (up to 25), optionally filtered to one member, with remaining time. |
| `/temprole remove user role` | Manage Roles | Revokes the temporary role immediately. |

### [Server stats](GrumpyServerstats-EN)

| Command | Who may | What happens |
|---|---|---|
| `/serverstats add channel type [template]` | Manage Server | Attaches a counter to the channel and renames it immediately. `template` with `{count}` as the number (max. 90 characters). |
| `/serverstats remove channel` | Manage Server | Detaches the counter from the channel. The channel stays and keeps its last name. |
| `/serverstats list` | Manage Server | All counters with channel, type and template. |

## Minecraft

### [Minecraft](GrumpyMinecraft-EN)

| Command | Who may | What happens |
|---|---|---|
| `/mc status` | Everyone | Overview of all servers (status, players, total). With the `server` option: detail view of one server with MOTD, version, ping, address, player list and server icon. Results are cached for 10 seconds. |
| `/mc setup ankuendigungen` | Manage Server | Sets the channel (`kanal`) for start/stop/restart announcements. Grumpy first checks that it can view the channel, send messages and embed links there. |
| `/mc setup livestatus` | Manage Server | Posts the live status embed in `kanal` and keeps it up to date. When moved to another channel, the old message is deleted. |
| `/mc setup aus` | Manage Server | Turns off the **announcements** (Announcements) or the **live status** (Live-Status), chosen with `was`. For the live status, the status message is removed. |
