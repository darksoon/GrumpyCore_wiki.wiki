# Minecraft (`minecraft`)

> 🇩🇪 [Deutsche Version](GrumpyMinecraft)

Your Minecraft servers' status right in Discord: `/mc status`, automatic start/stop/restart announcements, a self-updating live status embed and a “total Minecraft players” counter.

| | |
|---|---|
| Addon toggle | `addons.minecraft` in `config.yml` |
| Settings | `configs/modules/minecraft.yml` (dashboard: Module → Minecraft) |
| Dashboard | yes – Verwalten (Manage) → Minecraft (status, start/stop/restart) and Module → Minecraft (settings) |
| Channels/roles from config.yml | none; announcement and live status channels are set per server with `/mc setup` |
| Environment variable | `PELICAN_API_KEY`, `PELICAN_URL` (optional, see below) |

## Purpose

- **Check status:** who is online, which version, which MOTD, what's the ping?
- **Announcements:** Grumpy reports when a server is shutting down, goes offline, starts and is back online.
- **Live status:** an embed in a channel showing all servers with player counts that updates itself.
- **Counter:** with the [Server stats](GrumpyServerstats-EN) counter type `mc_players` a channel name shows the players of all servers combined (“🎮 Minecraft: 12 online”).

### How Grumpy detects the state

Grumpy pings every server regularly with a **Server List Ping** (the same thing the in-game server list does) – no extra software on the server.

- **Ping only (default):** Grumpy only knows “online” and “offline”. To avoid false alarms from short hiccups, a server only counts as offline after `offlineThreshold` failed pings.
- **With a Pelican panel:** if you provide a **client API key** (`pacc_…`) and a `pelicanId` per server, Grumpy also asks the panel. It then also detects **“starting”** and **“stopping”**, and the dashboard gets start/stop/restart buttons. An application key (`papp_…`) does **not** provide this state.

### One restart = one message

All announcements of one outage go into **one** Discord message that is edited as it progresses: 🟠 shutting down → 🔴 offline → 🔄 restarting → 🔄 back online after restart (with downtime). If the server is back within `restartWindowMinutes`, it counts as a restart. If the outage lasts longer, the next state change starts a new message (“is back online”) instead of editing a message buried far up. If set, the announcement contains the public address (`domain`) and the version.

## Setup

### In the dashboard

1. **Module → Minecraft** (editable on the main server only, see [Settings in the dashboard](Dashboard-Settings-EN)).
2. Under “Server” enter per server: ID, display name, short name, internal host and port (how Grumpy reaches the server), public address, colour, optionally the Pelican ID.
3. Optionally enter “Panel-Adresse” (panel address) and “Client-API-Schlüssel (pacc_…)”. After saving, the key is only shown masked.
4. Restart the bot so new servers appear in the `/mc status` choices and changed intervals take effect.
5. Set the announcement and live status channels by command (see below).

![Minecraft page with server status, players and power buttons](images/dashboard/minecraft.webp)

*Sample data: Minecraft page with server status, players and power buttons*

The page **Verwalten → Minecraft** shows status, players, MOTD and server icons. Details: [Minecraft in the dashboard](Dashboard-Minecraft-EN).

### Via command

1. Add servers to `configs/modules/minecraft.yml` (see [Settings](#settings)), restart the bot.
2. `/mc setup ankuendigungen kanal:#server-status` – start/stop/restart announcements.
3. `/mc setup livestatus kanal:#live-status` – self-updating embed.
4. Optional: `/serverstats add` with type “Minecraft players (all servers)” for the player counter.

(The subcommand and option names are German: `ankuendigungen` = announcements, `livestatus` = live status, `aus` = off, `kanal` = channel, `was` = what.)

### Storing the Pelican key safely

Preferably as the environment variable `PELICAN_API_KEY` (a startup variable in Pelican). It takes precedence over `pelican.apiKey` in the YAML, so the secret stays out of the file. The key from the environment only applies to the panel from `PELICAN_URL` (without that variable: the default panel address); if `pelican.url` points elsewhere, Grumpy does not use it.

The key is bound to the panel address:

- `pelican.url` must be an `https://` address.
- If you change `pelican.url` in the dashboard, you have to enter the key again ("Nach Änderung von pelican.url muss der Schlüssel neu eingegeben werden") – the stored key is never carried over to a new address.
- Only administrators and the server owner may change the `pelican` block (and the Minecraft settings as a whole). Create the key in the panel under **Account → API Keys** with an account that can see the servers.

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/mc status` | Everyone | Overview of all servers (status, players, total). With the `server` option: detail view of one server with MOTD, version, ping, address, player list and server icon. Results are cached for 10 seconds. |
| `/mc setup ankuendigungen` | Manage Server | Sets the channel (`kanal`) for start/stop/restart announcements. Grumpy first checks that it can view the channel, send messages and embed links there. |
| `/mc setup livestatus` | Manage Server | Posts the live status embed in `kanal` and keeps it up to date. When moved to another channel, the old message is deleted. |
| `/mc setup aus` | Manage Server | Turns off the **announcements** (Ankündigungen) or the **live status** (Live-Status), chosen with `was`. For the live status, the status message is removed. |

If a configured channel is deleted, Grumpy turns off that feature for this server by itself.

## Settings

File `configs/modules/minecraft.yml`:

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Minecraft module active. Off or without servers, no polling runs. |
| `pollIntervalSeconds` | `15` | Poll interval (seconds), 5–600: how often ping and panel are queried |
| `liveStatusIntervalSeconds` | `60` | Live embed refresh (seconds), 30–3600; only edited when something changed |
| `offlineThreshold` | `2` | Failed attempts until “offline” (1–10) – protects against false alarms from short hiccups |
| `restartWindowMinutes` | `20` | Restart window (minutes), 1–240: if a server is back this quickly it counts as a restart and everything goes into one message |
| `pingTimeoutMs` | `5000` | **Ping-Timeout (Millisekunden)** (ping timeout in ms), 500–30000 – how long Grumpy waits before a server counts as not responding |
| `pelican.url` | panel address from the template | Panel address (base URL of your Pelican panel), `https://` only |
| `pelican.apiKey` | empty | Client API key (`pacc_…`) – for “starting/stopping” and start/stop in the dashboard. Better set via `PELICAN_API_KEY`. |
| `servers[].id` | – | ID: 1–32 characters, letters/digits/`-`/`_`; choice value for `/mc status` |
| `servers[].name` | – | Display name (max. 64 characters) |
| `servers[].short` | – | Short name (max. 16 characters) for compact displays such as the live embed |
| `servers[].host` | – | Internal host Grumpy pings the server on: hostname or IP only. Loopback (`localhost`, `127.x`), `0.0.0.0` and link-local/metadata addresses are not allowed; addresses in the Docker network are |
| `servers[].port` | – | Internal port (1–65535) |
| `servers[].domain` | empty | Public address for players, shown in status and announcements |
| `servers[].color` | `#2ecc71` | Embed colour (hex `#rrggbb`) |
| `servers[].pelicanId` | empty | Pelican short ID (first 8 characters of the server UUID); needed for panel state and start/stop |

At most 20 servers. On first start Grumpy creates the file with example servers – replace them with your own.

Example:

```yaml
enabled: true
pollIntervalSeconds: 15
liveStatusIntervalSeconds: 60
offlineThreshold: 2
restartWindowMinutes: 20
pingTimeoutMs: 5000
pelican:
  url: "https://panel.example.org"
  apiKey: ""            # prefer env PELICAN_API_KEY
servers:
  - id: survival
    name: "Survival"
    short: "SURV"
    host: "mc.example.org"
    port: 25565
    domain: "play.example.org"
    color: "#2ecc71"
    pelicanId: "1a2b3c4d"
```

Per Discord server in the database: announcement channel, live status channel and the ID of the live status message.

## Examples

### Scenario: Nightly restart without channel spam

With a Pelican key and `restartWindowMinutes: 20`, a restart at 4 am produces **one** message that changes from “shutting down” via “restarting” to “back online after restart · downtime 3 min”.

### Scenario: Status channel for players

1. A `#server-status` channel where only Grumpy may write.
2. `/mc setup livestatus kanal:#server-status`
3. The embed shows “x/y servers online · n players” and the player count per server; it updates every minute when something changes.

## Troubleshooting

**“No Minecraft servers are configured”** – `servers` is empty. Add servers and restart the bot.

**New server missing from the `/mc status` choices** – The choices are registered at startup. Restart the bot.

**Only online/offline, never “starting”** – No or wrong key: it must be a **client key `pacc_…`**, and the server needs a `pelicanId`. Errors are logged once (`[minecraft]`, e.g. HTTP 403). Note: an IP restriction on the key may fail if the panel sits behind a proxy/CDN and sees a different IP.

**Server reported offline but running** – Grumpy can't reach `host`/`port` (firewall, wrong network, status/query disabled). Increase `pingTimeoutMs` or check host/port.

**“I'm missing permissions in #channel”** – Grumpy needs View Channel, Send Messages and Embed Links there.

**Duplicate start/stop announcements** – Another tool announces in parallel. After `/mc setup ankuendigungen`, switch the other one off.

## See also

- [Minecraft in the dashboard](Dashboard-Minecraft-EN)
- [Server stats](GrumpyServerstats-EN) (counter `mc_players`)
- [Configuration](Configuration-EN)
