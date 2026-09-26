# Announcements (`announcements`)

> 🇩🇪 [Deutsche Version](GrumpyAnnouncements)

Schedule messages that Grumpy posts at a fixed time – once or recurring (daily, weekly, monthly), optionally with a role ping.

| | |
|---|---|
| Addon toggle | `addons.announcements` in `config.yml` |
| Settings | no YAML, everything lives in the database |
| Dashboard | yes – Inhalte & Automationen (Content & Automations) → Inhalte erstellen (Create content) → tab “Ankündigungen” (area “Inhalte erstellen”) |
| Channels/roles from config.yml | none |

## Purpose

- Recurring notices (“community evening every Friday”, “backup tonight”) without anyone having to remember them.
- One-off announcements you prepare now and that go out automatically later.

Grumpy checks every minute whether an announcement is due. Recurring announcements are then moved to their next date. If the bot was offline for a while it does **not** replay every missed repetition; it posts once and jumps to the next date in the future.

## Setup

### In the dashboard

1. Open **Inhalte & Automationen → Inhalte erstellen** and pick the **Ankündigungen** tab.
2. Choose channel, time, text, repetition and optionally a ping role.
3. Save. Existing announcements can also be **edited** there (channel, text, time, repetition, ping role) or cancelled.

The dashboard additionally checks:
- Grumpy must be able to read and write in the channel, and **you** must be allowed to write there yourself.
- A ping role that is not “mentionable” (or @everyone) can only be set if you yourself have “Mention @everyone, @here and All Roles” (or are Administrator/owner). This also applies when you edit an existing announcement without touching the ping role – the role already stored is then checked against your permissions.

### Via command

```
/announce create channel:#news in:2h message:"Server maintenance at 10 pm" recurring:Weekly ping-role:@Updates
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/announce create` | Manage Server | Schedules an announcement. Options: `channel` (text or announcement channel, required), `in` (first send from now, e.g. `30m`, `2h`, `1d`, required), `message` (max. 1800 characters, required), `recurring` (One-time only / Daily / Weekly / Monthly, default: one-time), `ping-role` (optional). |
| `/announce list` | Manage Server | Lists all active announcements with ID, channel, next date, repetition and the start of the text (only visible to you). |
| `/announce cancel` | Manage Server | Cancels the announcement with the given `id` (autocomplete suggests active announcements). |

Durations: number + unit `s`, `m`, `h`, `d`, combinable (`1d12h`). A bare number counts as minutes.

## Settings

No YAML file. Per announcement Grumpy stores in the database:

| Field | Meaning |
|---|---|
| Channel | Target channel (text or announcement channel) |
| Text | Message text, max. 1800 characters |
| Ping role | optional; mentioned on its own line before the text |
| Next date | Time of the next send, at most about 1 year in the future |
| Repetition | none, daily, weekly or monthly |
| Created by | who created the announcement |

Limits: at most **25 active announcements per server**.

## Examples

### Scenario: Weekly community evening

1. `/announce create channel:#announcements in:3d message:"Community evening in voice tonight at 8 pm!" recurring:Weekly ping-role:@Events`
2. The first message goes out in three days, then every week at the same time.
3. No longer needed? `/announce list` → note the ID → `/announce cancel id:<ID>`.

### Scenario: One-off maintenance notice

`/announce create channel:#status in:90m message:"Maintenance starts now, about 15 minutes."` – without `recurring` it is sent exactly once.

## Troubleshooting

**“Invalid duration”** – The format is wrong (`2h30m` works, `2 hours` does not) or the time is more than one year ahead.

**Announcement was not posted** – The channel was deleted or Grumpy may not write there. The error is in the bot log (`[announcements]`). Recurring announcements still move on to their next date.

**Limit reached** – There are already 25 active announcements. Cancel old ones with `/announce cancel`.

**Command missing** – `addons.announcements` is off; restart the bot after switching it on.

## See also

- [Content & automations in the dashboard](Dashboard-Content-EN)
- [News](GrumpyNews-EN) – formatted news posts via DM
- [Events](GrumpyEvents-EN)
