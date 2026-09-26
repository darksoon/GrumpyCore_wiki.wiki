# Birthdays (`birthdays`)

> 🇩🇪 [Deutsche Version](GrumpyBirthdays)

Members save their birthday. On the day itself Grumpy posts a congratulation and optionally assigns a birthday role.

| | |
|---|---|
| Addon toggle | `addons.birthdays` in `config.yml` |
| Settings | `configs/modules/birthdays.yml` (dashboard: Modules → Geburtstage) |
| Dashboard | yes – Mitglieder & Moderation → Geburtstage (list, remove entries) |
| Channels/roles from config.yml | none – channel and role are in the module YAML |

## Purpose

- Every member stores day and month (no year) with `/birthday set`.
- On the birthday Grumpy posts the congratulation message in the configured channel and assigns the birthday role.
- On the following day Grumpy removes the role again automatically.
- The calendar day in **UTC** is what counts. Grumpy checks hourly, so a restart at midnight doesn't skip a birthday. Each birthday is celebrated only once per year.
- Members born on **29 Feb** are only celebrated in leap years.

## Setup

### In the dashboard

1. Select the main server → **Modules → Geburtstage**.
2. Choose the **Kanal** (channel) for congratulations (empty = no post).
3. Optionally choose the **Geburtstagsrolle** (birthday role; empty = no role).
4. Adjust **Glückwunsch-Text** (message text) and save.

![Birthday list, next one first](images/dashboard/geburtstage.webp)

*Sample data: Birthday list, next one first*

Under **Mitglieder & Moderation → Geburtstage** you see all saved birthdays, sorted by the next one ("today 🎂", "tomorrow", "in N days"). With "Manage Server" you can delete entries there.

### Via command

1. Set `channelId`, optionally `roleId` and `message` in `configs/modules/birthdays.yml`.
2. `/birthday reload` reloads the file without a restart.
3. Grumpy's role must be above the birthday role so it can assign it.

## Commands

| Command | Who | What happens |
|---|---|---|
| `/birthday set date` | Everyone | Saves your birthday. Format `DD.MM`, e.g. `24.12` (also `24-12` or `24/12`). Overwrites an earlier entry. |
| `/birthday remove` | Everyone | Deletes your own entry. |
| `/birthday upcoming` | Everyone | Birthdays in the next 30 days (ephemeral). |
| `/birthday reload` | "Manage Server" | Reloads `birthdays.yml`. |

## Settings

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | **Birthdays active** – off = no posts and no role. |
| `channelId` | `""` | **Channel** for the congratulation message. Empty = nothing is posted. |
| `roleId` | `""` | **Birthday role** – assigned for the birthday (UTC day) and removed the next day. Empty = no role. A newly entered role must be below your highest role and may not carry staff permissions (unless you are an administrator). |
| `message` | `🎉 Happy Birthday {{user}}! 🎂` | **Congratulation text**. `{{user}}` (with double curly braces) is replaced with a mention – the only placeholder. Example: `🎉 Alles Gute, {{user}}!` The text only pings the birthday person; `@everyone`, `@here` and roles in the text never ping. |

Stored per member and server: month, day and the year of the last congratulation.

## Examples

### Scenario: congratulation with role

```yaml
enabled: true
channelId: "123456789012345678"   # #general
roleId: "234567890123456789"      # role "Birthday kid 🎂"
message: "🎉 Happy birthday, {{user}}! Cake for everyone today. 🎂"
```

A member runs `/birthday set date:03.07`. On 3 July (UTC) the congratulation appears in `#general` and the member has the role "Birthday kid 🎂" for one day.

### Scenario: role only, no post

Leave `channelId` empty and set `roleId`. Birthday members quietly get the role – handy if the role is highlighted in colour in the member list.

## Troubleshooting

**No congratulation appeared** – `channelId` is empty or Grumpy can't send messages in the channel. The day still counts as done; there's no retry in the same year.

**Congratulation comes "too early" or "too late"** – Grumpy uses UTC. In Central Europe the birthday starts for Grumpy at 01:00 or 02:00 (summer time).

**Name doesn't appear in the text** – The placeholder is `{{user}}` with double braces. There is no placeholder for the age because no birth year is stored.

**Role isn't assigned** – Grumpy's highest role must be above the birthday role, and it needs "Manage Roles". Also, Grumpy never grants a role with staff permissions or dashboard access – this is re-checked before every grant (log: `[birthdays] role … not granted`).

**"Invalid date"** – Only `DD.MM` is allowed, e.g. `05.11`. Don't include a year.

## See also

- [Dashboard: Members & Moderation](Dashboard-Members-EN)
- [Permission model](Permissions-EN)
