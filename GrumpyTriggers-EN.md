# Triggers (`triggers`)

> 🇩🇪 [Deutsche Version](GrumpyTriggers)

Automatic replies to keywords ("tags"): when someone writes a defined word or phrase, Grumpy replies directly to the message – no command needed.

| | |
|---|---|
| Addon toggle | `addons.triggers` in `config.yml` |
| Settings | no YAML – everything lives in the database |
| Dashboard | yes – Content & automations → Commands & triggers → tab "Text triggers" |
| Channels/roles from config.yml | none (triggers only react on the main server `guildId`) |

## Purpose

- Answer recurring chat questions automatically ("how do I join the server" → IP and instructions).
- Keyword hints, e.g. point to the download page when someone mentions "modpack".

Unlike [custom commands](GrumpyCommands-EN), nobody has to type a command – the trigger reacts to normal messages.

## Setup

### In the dashboard

**Content & automations → Commands & triggers → Text triggers → New trigger**: keyword, "trigger on" (exactly this text / text contains keyword), response type (text or embed) and response. The dashboard shows "x of 50 triggers".

![Custom commands with text, embed and role-toggle commands](images/dashboard/befehle-trigger-en.webp)

*Sample data: Custom commands with text, embed and role-toggle commands*

### With commands

```
/trigger add keyword:server ip match-type:contains type:text response:Our IP: play.example.net
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/trigger add keyword match-type type response` | Manage Server | Creates a trigger. `match-type`: `contains` or `exact`; `type`: `text` or `embed` (JSON). |
| `/trigger remove keyword` | Manage Server | Deletes the trigger (autocomplete). |
| `/trigger list` | Everyone | Lists all triggers. |
| `/trigger info keyword` | Everyone | Details: keyword, match type, type, response, uses. |

## Settings

No YAML. For each trigger Grumpy stores in the database: keyword, match type, response type, response, creator, use counter and a fixed cooldown.

| Rule | Value |
|---|---|
| Max. triggers per server | 50 |
| Keyword | up to 200 characters, case-insensitive, unique |
| Response | up to 2000 characters |
| Cooldown per trigger | 15 seconds (the same trigger won't fire more often) |
| `exact` | the whole message must equal the keyword |
| `contains` | the keyword appears anywhere in the message |
| Embed JSON | only `title`, `description` and `color` (hex, e.g. `#5865F2`); at least title or text |

Text and embeds may contain placeholders such as `%user_mention%` or `%guild_name%`. Mentions in replies ping nobody. Messages from bots never fire triggers.

## Examples

### Scenario: IP question in chat

```
/trigger add keyword:ip match-type:contains type:embed response:{"title":"🎮 How to join","description":"Address: play.example.net\nVersion: 1.21","color":"#57F287"}
```

### Scenario: exact input only

`/trigger add keyword:!rules match-type:exact type:text response:The rules are in #rules.` – only reacts when the message is exactly `!rules`.

## Troubleshooting

**Trigger does not react** – Cooldown (15 s) still active, or the message came from a server other than the main server. With `exact` the whole message must match.

**"Limit reached"** – 50 triggers per server. Delete old ones with `/trigger remove`.

**Embed rejected** – Only `title`, `description`, `color` are allowed. Other fields (e.g. `footer`) cause an error.

**Trigger fires too often** – `contains` with a very short keyword ("ip" is also inside "tip"). Use a longer keyword or `exact`.

## See also

- [Custom commands](GrumpyCommands-EN)
- [Embed builder](GrumpyEmbed-EN)
- [Dashboard: content & automations](Dashboard-Content-EN)
