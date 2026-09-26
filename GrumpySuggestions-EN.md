# Suggestions (`suggestions`)

> 🇩🇪 [Deutsche Version](GrumpySuggestions)

Members submit suggestions via slash command, the community votes with reactions, and the team sets a status. The author gets a DM on every status change.

| | |
|---|---|
| Addon toggle | `addons.suggestions` in `config.yml` |
| Settings | `configs/modules/suggestions.yml` (dashboard: Modules → Suggestions) |
| Dashboard | yes – Mitglieder & Moderation → Suggestions (review, set status) |
| Channels/roles from config.yml | `channels.suggestions` (fallback when `channelId` is empty) |

## Purpose

- One channel acts as the suggestion board: every suggestion is posted as an embed with a running number (`#12`).
- Grumpy automatically adds 👍 and 👎 (configurable) under each suggestion as a vote.
- Optionally, each suggestion gets its own discussion thread.
- The team assigns one of five statuses: **Pending** (`pending`), **Approved** (`approved`), **Denied** (`denied`), **In progress** (`in-progress`), **Implemented** (`implemented`). The embed is updated, optionally with a note.

## Setup

### In the dashboard

1. Select the main server and open **Modules → Suggestions**.
2. Set **Channel** (channel) to your suggestion channel (or leave it empty and set the `suggestions` channel under **Channels & roles**).
3. Use **Staff roles** (staff roles) to define who may change the status besides "Manage Server".
4. Save – the change applies immediately.

![Suggestions with status and notes](images/dashboard/vorschlaege-en.webp)

*Sample data: Suggestions with status and notes*

Manage submitted suggestions under **Mitglieder & Moderation → Suggestions**: filter by status, change the status, add a note. The author is notified exactly as with the command.

### Via command

1. Put the channel ID into `configs/modules/suggestions.yml` → `channelId`, or set the `suggestions` channel centrally with `/settings channel`.
2. Restart the bot or wait until the YAML is reloaded (saving in the dashboard reloads immediately).
3. Test with `/suggestion submit`.

## Commands

| Command | Who | What happens |
|---|---|---|
| `/suggestion submit text` | Everyone | Submits a suggestion. Length between `minLength` and `maxLength`, then the cooldown applies. Ephemeral reply with the number. |
| `/suggestion status id status [note]` | "Manage Server" or one of the `staffRoles` | Sets the status (Pending, Approved, Denied, In progress, Implemented), updates the embed and DMs the author (if `dmOnStatusChange` is on). Note max. 300 characters. |
| `/suggestion list [status]` | Everyone | Shows the latest 15 suggestions, optionally filtered by status (ephemeral). |
| `/suggestion top [limit]` | Everyone | Ranking by votes (👍 minus 👎), read live from the reactions. Only the 50 newest suggestions are considered; `limit` 1–25, default 10. |

## Settings

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | **Suggestions active** – off = all commands reply "disabled". |
| `channelId` | `""` | **Channel** for new suggestions. Empty = `channels.suggestions` from `config.yml`. |
| `cooldownMinutes` | `60` | **Cooldown (minutes)** – waiting time (minutes) between two suggestions by the same member (0–1440, 0 = off). |
| `minLength` | `10` | **Minimum length (characters)** of a suggestion. |
| `maxLength` | `500` | **Maximum length (characters)**. Also registered as the input limit of the slash option (max. 4000) – that limit only changes after a restart. |
| `voteUpEmoji` | `👍` | **Upvote emoji**. |
| `voteDownEmoji` | `👎` | **Downvote emoji**. |
| `dmOnStatusChange` | `true` | **DM the author on status change**. |
| `staffRoles` | `[]` | **Staff roles** allowed to change the status. Empty = "Manage Server" only. |
| `threadEnabled` | `true` | **Create a discussion thread** for each new suggestion. If that fails, the suggestion is still posted. |
| `threadAutoArchiveMinutes` | `1440` | **Archive thread after (minutes)** – allowed: `60`, `1440`, `4320`, `10080`. |

Stored per suggestion in the database: number, author, text, status, channel, message and note.

## Examples

### Scenario: suggestion board with a staff role

You want the role "Community Team" to handle suggestions without having "Manage Server".

1. Dashboard → **Modules → Suggestions** → **Staff roles**: add "Community Team".
2. A member runs `/suggestion submit text:A Minecraft event channel would be cool`.
3. Grumpy posts `#7` in the suggestion channel, adds 👍/👎 and opens a thread.
4. The team runs `/suggestion status id:7 status:In progress note:Coming next week` – the embed shows the new status, the author gets a DM.

### Scenario: slowing down spam

Set `cooldownMinutes` to `720` and `minLength` to `30`. That allows at most two suggestions per member per day and rejects one-word suggestions.

## Troubleshooting

**"No suggestion channel configured"** – Neither `channelId` nor `channels.suggestions` is set. Fill in one of them.

**No thread appears** – Grumpy needs "Create Public Threads" in the suggestion channel. Without it the suggestion is posted without a thread.

**Member gets no DM** – The member has DMs from server members disabled. The status is still set.

**`/suggestion top` ignores old suggestions** – Only the 50 newest suggestions are evaluated, because votes are read live from Discord.

**Staff member can't set a status** – The role is missing from `staffRoles`, or the member lacks "Manage Server".

## See also

- [Polls](GrumpyPolls-EN) – for quick votes with fixed answers
- [Dashboard: Members & Moderation](Dashboard-Members-EN)
- [Configuration](Configuration-EN)
