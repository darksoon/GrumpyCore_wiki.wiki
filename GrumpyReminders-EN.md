# Reminders (`reminders`)

> 🇩🇪 [Deutsche Version](GrumpyReminders)

Personal reminders for every member: when the time is up, Grumpy sends you a direct message.

| | |
|---|---|
| Addon toggle | `addons.reminders` in `config.yml` |
| Settings | no YAML, everything lives in the database |
| Dashboard | no (personal command, intentionally not in the dashboard) |
| Channels/roles from config.yml | none |

## Purpose

“Remind me about the server restart in 2 hours” – without an external app. Every member only sees and manages their own reminders.

- Grumpy checks every **30 seconds** whether reminders are due.
- Delivery via **DM**. If your DMs are closed (or Grumpy no longer shares a server with you), Grumpy posts the reminder with a mention in the channel where you created it instead.
- Reminders survive bot restarts (they live in the database).

## Setup

### In the dashboard

Not available – reminders are personal and are created by command only. You can still switch the module on and off under **Modules**.

### Via command

```
/remind add in:2h message:Restart the server
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/remind add` | Everyone | Creates a reminder. Options: `in` (duration, e.g. `30m`, `2h`, `1d12h`, required, max. 1 year), `message` (text, max. 500 characters, required). Reply (only for you) with ID `R-…` and time. |
| `/remind list` | Everyone | Shows your pending reminders with ID `R-…`, time and start of the text (only for you). |
| `/remind cancel` | Everyone (own only) | Deletes your reminder with the given `id` (number without `R-`). |

Durations: number + unit `s`, `m`, `h`, `d`, combinable. A bare number counts as minutes.

## Settings

No YAML file. Per reminder Grumpy stores: user, server, origin channel (for the fallback), text and due time.

Limits: at most **25 pending reminders per user**, text max. 500 characters, duration max. 1 year.

## Examples

### Scenario: Don't miss an event

1. `/remind add in:1d message:Community evening at 8 pm!`
2. Tomorrow at the same time the DM from Grumpy arrives.
3. Not needed after all? `/remind list` → `R-17` → `/remind cancel id:17`.

## Troubleshooting

**No DM received** – Your DMs for this server are closed. The reminder is then posted with a mention in the origin channel. If that was deleted too, it is lost (log entry `[reminders]`).

**“Invalid duration” / “too long”** – Check the format (`1h30m`, not `1.5 hours`); more than one year is not allowed.

**Limit reached** – 25 pending reminders per person. Delete old ones with `/remind cancel`.

## See also

- [Announcements](GrumpyAnnouncements-EN) – scheduled messages for everyone
- [Command reference](Command-Reference-EN)
