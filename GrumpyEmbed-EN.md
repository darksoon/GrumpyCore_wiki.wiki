# Embed builder (`embed`)

> 🇩🇪 [Deutsche Version](GrumpyEmbed)

Build embeds interactively without writing JSON by hand: `/embed build` opens a private editing window with buttons, forms and a live preview. Done? **Send** – the embed appears in the current channel.

| | |
|---|---|
| Addon toggle | `addons.embed` in `config.yml` |
| Settings | none – drafts live in memory only (30 minutes) |
| Dashboard | yes – Content & automations → Create content → tab "Send embed" |
| Channels/roles from config.yml | none |

## Purpose

- Post rules, info or announcements as a clean embed.
- Generate embed JSON for [custom commands](GrumpyCommands-EN) (`/cc add type:embed`).
- Import existing JSON, adjust it and send it again.

## Setup

### In the dashboard

**Content & automations → Create content → Send embed**: pick a channel, fill in title, description, colour, link, author, footer, thumbnail, large image, fields (with "display inline") and timestamp. On the right you see a Discord-style preview; **Send** posts the embed.

![“Inhalte erstellen” → send embed, with preview](images/dashboard/erstellen-embed.webp)

*Sample data: “Inhalte erstellen” → send embed, with preview*

### With commands

1. Go to the target channel and run `/embed build`.
2. Fill in the parts with the buttons (see below). The preview updates after every input.
3. **Send** – the embed is posted in the channel and the editing window closes.

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/embed build` | Manage Server | Starts an empty builder (discards an older, unsent draft). |
| `/embed from-json json` | Manage Server | Starts the builder with existing embed JSON (validated before it is accepted). |

### Builder buttons

| Button | Content |
|---|---|
| 📝 Title & text | Title, description, colour (hex, e.g. `#5865F2`), link (URL) |
| 👤 Author | Name, icon URL, link |
| 🦶 Footer | Text, icon URL |
| 🖼️ Images | Thumbnail (small, top right), image (large, bottom) |
| Field + / Field - | Add a field (name, value, inline yes/no) or remove the last one |
| Import JSON | Paste existing embed JSON |
| Send | Posts the embed in the current channel |
| Export JSON | Shows the JSON (compatible with `/cc add type:embed`) |
| Cancel | Discards the draft |

## Settings

No YAML and no database. Limits:

| Rule | Value |
|---|---|
| Fields per embed | max. 25 |
| Total length | max. 6000 characters (Discord limit) – sending is blocked above that |
| Session | one per person, expires after 30 minutes of inactivity |
| URLs | `http(s)://` only |
| Author icon/link | only together with an author name |
| Footer icon | only together with a footer text |

Placeholders such as `%guild_name%` or `%user_mention%` are replaced in the preview and when sending.

## Examples

### Scenario: rules embed as a custom command

1. `/embed build`, title "📜 Rules", text with the rules, colour `#ED4245`.
2. **Export JSON** and copy it.
3. `/cc add name:rules type:embed response:<JSON>` – now everyone can show the rules with `/cmd name:rules`.

> `/cc` and [triggers](GrumpyTriggers-EN) only use `title`, `description` and `color` from the JSON.

### Scenario: rework an existing embed

`/embed from-json json:{"title":"Old","description":"…"}` → make changes → **Send**.

## Troubleshooting

**"Session expired or replaced"** – 30 minutes without activity, or you opened a newer builder. Start again with `/embed build`.

**"The embed is too large"** – Title, text and fields together exceed 6000 characters. Shorten them.

**"The bot cannot send in this channel"** – Grumpy lacks "Send Messages" / "Embed Links" in the channel.

**URL rejected** – Only complete `https://…` addresses.

## See also

- [Custom commands](GrumpyCommands-EN)
- [Announcements](GrumpyAnnouncements-EN)
- [Dashboard: content & automations](Dashboard-Content-EN)
