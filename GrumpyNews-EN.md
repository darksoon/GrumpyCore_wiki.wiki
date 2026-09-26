# News (`news`)

> 🇩🇪 [Deutsche Version](GrumpyNews)

Authorised users send Grumpy a direct message and are guided step by step through a news post. Grumpy posts the result as an embed in the news channel.

| | |
|---|---|
| Addon toggle | `addons.news` in `config.yml` |
| Settings | `configs/modules/news.yml` (dashboard: Module → News) |
| Dashboard | yes – settings only (Module → News); posting happens via DM |
| Channels/roles from config.yml | `channels.news` (target channel, required) |

## Purpose

Structured news with title, text and an optional image – no slash command, no embed JSON, and the authors don't need write access to the news channel. If the news channel is an **announcement channel**, Grumpy automatically publishes the post to following servers as well (crosspost).

## Setup

### In the dashboard

1. **Channels & roles** (Channels & roles): set the **News** channel (`channels.news`).
2. **Modules → News**: under “Authorized users (IDs)” (authorised users) enter the Discord user IDs that may post. Optionally adjust reactions and the time limit.

Getting a user ID: Discord → Settings → Advanced → enable Developer Mode → right-click the user → “Copy User ID”.

### Via command

There is no slash command. You can also set the channel with `/settings channel` (see [Settings](GrumpySettings-EN)); the authorised users live in `configs/modules/news.yml`.

### Flow in the DM

1. DM Grumpy the word **`news`**. (Other DMs without a running session are ignored.)
2. Grumpy asks for the **title** (max. 256 characters).
3. Then for the **content** (max. 4000 characters).
4. Then for an **image**: a direct `https://` URL ending in `.png`, `.jpg`/`.jpeg`, `.gif` or `.webp` – or `skip` / `nein` / `no`.
5. Grumpy shows a **preview** and asks whether to post: `ja`/`j`/`yes`/`y` posts, `nein`/`n`/`no` discards.
6. `abbrechen` or `cancel` aborts at any step.

`@everyone` and `@here` in title or text are defused and ping nobody. The post receives the configured reactions and the author's name in the footer.

## Commands

No slash commands. Control happens via DM keywords only:

| Input (DM) | Who may use it | What happens |
|---|---|---|
| `news` | Users in `adminIds` | Starts a new news session |
| `abbrechen` / `cancel` | running session | Aborts the session |
| `skip` / `nein` / `no` | image step | Post without image |
| `ja` / `nein` (or `yes` / `no`) | preview | Post or discard |

## Settings

File `configs/modules/news.yml`:

| Key | Default | Meaning |
|---|---|---|
| `adminIds` | `[]` | Authorised users (IDs) – only these user IDs may post news via DM |
| `reactions` | `["👍", "❤️", "🎉"]` | Automatic reactions added under every news post |
| `sessionTimeoutSeconds` | `600` | Input time limit (seconds), 30–3600. After that the session expires and Grumpy tells you. |

## Examples

### Scenario: Update news with an image

1. Upload the image to any Discord channel, right-click → **Copy Link**.
2. DM Grumpy: `news` → title “Modpack update 1.4” → text with changelog → paste the image link.
3. Check the preview, reply `yes`. The post appears in the news channel with 👍 ❤️ 🎉.

## Troubleshooting

**Grumpy doesn't react to the DM** – Your user ID is not in `adminIds`, or you didn't start with `news`. DMs from Grumpy must also be allowed (server privacy settings).

**“News channel missing”** – `channels.news` is empty, points to a deleted channel or to something that isn't a text/announcement channel. The session is kept: fix the channel and send `yes` again.

**Image rejected** – Only direct `https://` links ending in an image extension (query parameters after it are fine).

**Session expired** – After `sessionTimeoutSeconds` without a reply the draft is dropped. Start again with `news`.

## See also

- [Announcements](GrumpyAnnouncements-EN) – scheduled messages
- [Configuration](Configuration-EN)
- [Settings editor in the dashboard](Dashboard-Settings-EN)
