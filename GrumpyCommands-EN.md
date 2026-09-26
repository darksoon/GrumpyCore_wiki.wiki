# Custom commands (`customcmd`)

> 🇩🇪 [Deutsche Version](GrumpyCommands)

Server-defined commands without programming: a text reply, an embed or a role toggle. Admins create them with `/cc` or in the dashboard, members run them with `/cmd <name>`.

| | |
|---|---|
| Addon toggle | `addons.customcmd` in `config.yml` |
| Settings | no YAML – everything lives in the database (per server) |
| Dashboard | yes – Content & automations → Commands & triggers → tab "Custom commands" |
| Channels/roles from config.yml | none |

## Purpose

- Answer frequent questions ("What's the server IP?") with one command.
- Make rules or info available as a nice embed.
- Let members toggle a harmless role on and off themselves (e.g. a notification role).

All custom commands run through **one** slash command `/cmd` with autocomplete – Discord doesn't need to re-register anything, new commands are usable immediately.

## Setup

### In the dashboard

**Content & automations → Commands & triggers → Custom commands → New command**: name, type (Text / Embed (JSON) / Role on/off), response or "role to toggle", description and optionally "only for these roles (empty = everyone)". The type cannot be changed after creation. The dashboard shows how often each command has been used.

![Custom commands with text, embed and role-toggle commands](images/dashboard/befehle-trigger-en.webp)

*Sample data: Custom commands with text, embed and role-toggle commands*

### With commands

```
/cc add name:ip type:text response:Our server IP: play.example.net description:Server address
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/cmd name` | Everyone (or only the allowed role) | Runs a custom command. Autocomplete only shows commands you may use. |
| `/cc add name type response [description] [allowed-role]` | Manage Server | Creates a command. `type`: `text`, `embed` (JSON) or `role-toggle` (which additionally needs "Manage Roles"). |
| `/cc edit name [response] [description] [allowed-role] [clear-permissions]` | Manage Server | Changes response, description or role restriction. `clear-permissions:true` removes the restriction (not together with `allowed-role`). |
| `/cc delete name` | Manage Server | Deletes the command. |
| `/cc list` | Everyone | Lists the commands. Role-restricted ones are only shown to those who may use them (admins see all). |
| `/cc info name` | Everyone (same visibility rule) | Type, uses, creator, description. |

### Command types

| Type | `response` contains | Behaviour |
|---|---|---|
| `text` | Text (max. 2000 characters) | Replies with the text. Placeholders such as `%user_mention%`, `%guild_name%` are replaced; mentions ping nobody. |
| `embed` | JSON with `title` and/or `description`, optional `color` (hex) | Replies with an embed. The format matches the JSON export of the [embed builder](GrumpyEmbed-EN). |
| `role-toggle` | Role ID | Gives the caller the role or takes it away again (private reply). |

**Names:** 1–32 characters, only `a–z`, `0–9`, `_` and `-` (lower-cased).

## Settings

No YAML. For each command Grumpy stores in the database: name, type, response, description, allowed roles, creator and use counter.

### Safety rules for `role-toggle`

Only members who have **"Manage Roles"** themselves (or the server owner) may create a `role-toggle` command – because afterwards **anyone** using the command can give themselves the role. Otherwise: "Only members with “Manage Roles” may create a `role-toggle` command."

Grumpy rejects a role if it …

- is managed by an integration (bot/booster role),
- is as high as or higher than Grumpy's highest role,
- has dangerous permissions: Administrator, Manage Server, Manage Roles, Manage Channels, Manage Webhooks, Ban/Kick/Moderate Members, Manage Messages or Mention @everyone,
- grants dashboard access (a role from the dashboard role rules),
- is as high as or higher than your own highest role (unless you are the server owner).

The check runs on creation **and** on every execution.

## Examples

### Scenario: rules embed

```
/cc add name:rules type:embed response:{"title":"📜 Server rules","description":"1. Respect\n2. No spam","color":"#5865F2"}
```

Tip: design it with `/embed build`, **export JSON** and paste the result here.

### Scenario: self-service notification role

```
/cc add name:news-ping type:role-toggle response:123456789012345678 description:News ping on/off
```

Members type `/cmd name:news-ping` – once on, again off.

### Scenario: team-only command

```
/cc add name:mod-help type:text response:Guide: … allowed-role:@Team
```

## Troubleshooting

**"Command already exists"** – Names are unique per server. Use `/cc edit`.

**Embed JSON rejected** – It must be a JSON object with `title` or `description` as text.

**Role toggle says "role too high" / "dangerous"** – See the safety rules above. Drag Grumpy's role above the target role in the server settings.

**Command missing from autocomplete** – It is restricted to a role you don't have.

## See also

- [Triggers](GrumpyTriggers-EN) – automatic replies without a command
- [Embed builder](GrumpyEmbed-EN)
- [Self-assignable roles](GrumpyReactionRoles-EN) – roles via button/menu
- [Dashboard: content & automations](Dashboard-Content-EN)
