# Setup wizard

> 🇩🇪 [Deutsche Version](Setup-Wizard)

Since **version 2.4.0** you do not have to write a single line of `config.yml` for the first setup. If the bot token or server ID is missing on start, Grumpy first opens a **setup page in your browser**: enter the token, pick your server, optionally set up the dashboard – and the bot carries on starting, without a restart.

The classic way still works just the same: fill in `configs/config.yml` (see [first setup](First-Setup-EN)) and restart. If token and server ID are set, the wizard does not appear at all.

## When does the wizard appear?

| Situation | What happens |
|---|---|
| No `configs/config.yml` | template is created, wizard starts |
| Token or `guildId` still placeholders (`PASTE_YOUR_BOT_TOKEN_HERE`, `000…`) | wizard starts |
| `DISCORD_TOKEN` set (panel, `.env`) but no server ID | wizard only asks for the server |
| Token and server ID set | normal start, no wizard |
| `SETUP_WIZARD=false` | old behaviour: write template, bot exits |

## Opening it

On start the console (Pelican console, `docker compose logs`, `journalctl -u grumpy`) shows a box like this:

```text
════════════════════════════════════════════════════════════════
  Grumpy — first-time setup / Ersteinrichtung
  configs/config.yml has no bot token or server ID yet.

  Open in your browser / Im Browser öffnen:
     http://<server-address>:3100/setup
     (Docker: http://localhost:3100/setup — or through an SSH tunnel)
  Setup code: K7QM-4XTB

  Prefer the file? Fill in configs/config.yml and restart.
════════════════════════════════════════════════════════════════
```

Open that address, where `<server-address>` is your server's IP or name. The port is the dashboard port (default `3100`; with Pelican the server's allocation).

| Installation | Address |
|---|---|
| Pelican | `http://<allocation IP>:<port>/setup` |
| Docker (example compose, port bound to `127.0.0.1` only) | on the server itself `http://localhost:3100/setup`; from your PC via SSH tunnel: `ssh -L 3100:127.0.0.1:3100 user@server`, then `http://localhost:3100/setup` |
| Native | `http://<server>:3100/setup`. If a firewall blocks the port, use the SSH tunnel as well. |

> **Unencrypted?** The setup page uses plain HTTP. Only enter token and secret on your own network or through an SSH tunnel. The page warns you itself when the connection is not encrypted.

## The steps

**1. Access.** Enter the **setup code** from the console. That way nobody who happens to reach the page can take over your bot. Five wrong attempts lock the input for one minute.

![Enter the setup code](images/dashboard/setup-1-code-en.webp)

**2. Bot.** The page explains how to get the token from the Developer Portal. After “Check token” it shows your bot's name and ID and checks the two required **intents** (Server Members, Message Content). If they are missing, **“Enable automatically”** turns them on through the Discord API. If that does not work (e.g. for verified bots on more than 100 servers), a link takes you straight to the right page in the portal.

![Check token and enable intents](images/dashboard/setup-2-bot-en.webp)

**3. Server.** You see every server the bot is already on and pick yours. If it is on none yet, **“Invite bot”** invites it with every permission the modules need (without Administrator). Then click “Refresh list”.

![Choose a server](images/dashboard/setup-3-server-en.webp)

**4. Dashboard.** Pick the bot language and whether you want the [web dashboard](Dashboard-EN) (recommended: afterwards everything works in the browser).

- **Client secret:** in the portal under *OAuth2 → Client Secret → Reset Secret*. The wizard checks that it belongs to your bot.
- **Dashboard address:** prefilled with the address you opened the page with. With your own domain and a reverse proxy (see [dashboard](Dashboard-EN)) enter e.g. `https://dash.your-domain.com`.
- After “Check” the wizard **registers the login address** `<address>/auth/callback` with Discord automatically. If that fails, it shows the address to copy plus the link to *OAuth2 → Redirects*.
- A dedicated `sessionSecret` (key for the login cookies) is generated automatically.

![Set up the dashboard](images/dashboard/setup-4-dashboard-en.webp)

**5. Done.** The summary shows everything once more. **“Save & start bot”** writes `configs/config.yml` (readable by the bot only, mode `600`) and starts the bot.

![Summary](images/dashboard/setup-5-fertig-en.webp)

If the dashboard runs under the same address as the wizard, the page waits until the bot is online and then shows **“Open dashboard”**. That is where you set up channels, roles and modules. For the first login you need the *Manage Server* permission on the server.

![Bot is starting](images/dashboard/setup-6-gestartet-en.webp)

## What gets written

| Key in `config.yml` | Value |
|---|---|
| `token` | the checked token (skipped when it comes from `DISCORD_TOKEN`) |
| `guildId` | the chosen server (skipped with `GUILD_ID`) |
| `language` | `de` or `en` |
| `channels.*`, `roles.*` | placeholders `CHANNEL_ID`/`ROLE_ID` are cleared so the dashboard shows empty pickers |
| `dashboard.enabled`, `clientId`, `clientSecret`, `publicUrl`, `port` | only with the dashboard; `clientId` = your application ID |
| `dashboard.sessionSecret` | 64 random hex characters |

Comments and order of the file are kept. You can change everything later as usual in the file, with [`/settings`](GrumpySettings-EN) or in the [dashboard](Dashboard-EN).

## Security

- The page **only** runs while setup is missing. After saving it is gone, and the port serves the dashboard from then on.
- Every call needs the setup code. It is only printed in the console/log and is new on every start.
- On save the bot checks everything again itself: token valid, intents on, bot on the chosen server, client secret matching. A tampered browser cannot skip steps.
- Token and secret are never sent back to the browser and never logged.
- The page allows no foreign scripts (content security policy with nonce) and cannot be embedded.

## Troubleshooting

| Problem | Fix |
|---|---|
| Page does not load | wrong port or blocked by a firewall. Docker example: `localhost` only, so use the SSH tunnel. Pelican: use the allocation port. |
| “Wrong code” | use the code from the **current** start, it changes on every restart |
| “Too many attempts” | wait one minute |
| “Discord does not know this token” | portal *Bot → Reset Token*, paste the new token |
| Intents cannot be enabled automatically | turn on both switches in the portal under *Bot → Privileged Gateway Intents*, then “Check again” |
| Server missing from the list | invite the bot, then “Refresh list” |
| “Client secret does not belong to this bot” | reset the secret in the portal and copy it again. It belongs to the same application as the token. |
| Dashboard login says *invalid redirect_uri* | add the address from step 4 under *OAuth2 → Redirects* |
| Wizard should never appear | set `SETUP_WIZARD=false`, then the classic way applies |

## See also

- [Installation](Installation-EN) · [with Docker](Installation-Docker-EN) · [without containers](Installation-Native-EN)
- [First setup (manual)](First-Setup-EN)
- [Dashboard](Dashboard-EN)
- [Configuration](Configuration-EN)
