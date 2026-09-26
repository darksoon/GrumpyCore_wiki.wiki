# Dashboard: Minecraft

> 🇩🇪 [Deutsche Version](Dashboard-Minecraft)

The page **Manage → Minecraft** ("Ob die Minecraft-Server laufen, wer gerade spielt und wie schnell sie antworten …" – whether the Minecraft servers are running, who is playing and how fast they respond, polled regularly, by default every 15 seconds) shows every Minecraft server configured in the [Minecraft module](GrumpyMinecraft-EN) and – if set up – lets you start, stop and restart them.

Required area: **Minecraft status**. You add servers and their addresses under **Modules → Minecraft** ([Settings](Dashboard-Settings-EN)) – since 2.1.1 only administrators and the server owner may change the Minecraft settings.

The server list is only available on the **main server**. On other servers the page stays empty because the configuration contains internal addresses.

## What you see

One card per server:

| Item | Meaning |
|---|---|
| Name and server icon | from the configuration or the icon the server reports |
| Address | the public domain; clicking copies it ("kopiert") |
| Status | **Online**, **Offline**, **Starting** (starting), **Shutting down** (stopping) or **Unknown** (unknown) |
| Spieler (players) | online / maximum |
| Version | version reported by the server |
| Ping | response time in ms |
| MOTD | message of the day |
| Player list | the names the server includes in its status |

![Minecraft page with server status, players and power buttons](images/dashboard/minecraft-en.webp)

*Sample data: Minecraft page with server status, players and power buttons*

If a server does not respond, the card says "The server is not responding right now." (not responding). With no servers configured: "Keine Server konfiguriert (Minecraft-Modul)."

> **"Starting" and "Shutting down"** (starting/stopping) are only available with a Pelican connection. Without a panel key Grumpy only knows online/offline (via server list ping).

## Start, stop, restart

The buttons **Start** (start), **Stop** (stop) and **Restart** (restart) only work if all of the following apply:

1. You are on the **main server**.
2. You have **Administrator** there (or are the owner).
3. A **Pelican connection** is set up: `pelican.url` and a panel **client API key**, either as the environment variable `PELICAN_API_KEY` or in `minecraft.yml` under `pelican.apiKey`.
4. The server has a **Pelican ID** in the configuration (`servers[].pelicanId`).

Before every action the dashboard asks for confirmation, e.g. "*Name* wirklich stoppen? Alle Spieler werden getrennt." (really stop? all players will be disconnected). Afterwards it confirms that the command was sent. The status updates with the next polling run.

Notices on the page:

| Notice | Cause |
|---|---|
| "Server control is not set up. Add Pelican credentials in the Minecraft settings." | no Pelican key stored |
| "Only administrators of the main server may control Minecraft servers." | other server or not an administrator |

The key is never shown in the settings editor, only as "Gespeichert (verborgen)" (see [Settings](Dashboard-Settings-EN#secret-values)). Every power action is recorded in the [audit log](Dashboard-Audit-Log-EN).

## Troubleshooting

**All servers "Unknown" or "Offline" although they are running** – `host`/`port` in `minecraft.yml` must be reachable from the bot's point of view (with Docker often an internal address, not the public domain). See [Minecraft](GrumpyMinecraft-EN).

**Buttons greyed out** – See the four conditions above. If only the Pelican ID is missing for a server, Grumpy rejects the action for that server.

**Pelican reports an error** – The key must be a **client** key with access to the server, not an application key.

## See also

- [Minecraft module](GrumpyMinecraft-EN)
- [Overview & trends](Dashboard-Overview-EN) – Minecraft tile and server list
