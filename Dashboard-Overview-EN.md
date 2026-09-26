# Dashboard: Overview & trends

> 🇩🇪 [Deutsche Version](Dashboard-Overview)

The **Übersicht** (overview) is a server's start page in the [dashboard](Dashboard-EN) (menu item **Dashboard**). It shows "Was auf *server name* los ist …" (what's going on: members, open tickets, moderation of the last 7 days and the latest events).

Required area: **Übersicht und Statistik** (read is enough). Without access to it you land directly on the first area you are allowed to see.

## Direkt erledigen (quick actions)

Shortcuts that only appear if you may open the respective area:

| Tile | Leads to |
|---|---|
| Tickets ansehen (view tickets) | [Tickets](Dashboard-Members-EN#tickets) |
| Inhalt erstellen (create content) | [Create content](Dashboard-Content-EN#create-content) |
| Module einstellen (configure modules) | [Modules](Dashboard-Settings-EN) (main server only) |
| Minecraft prüfen (check Minecraft) | [Minecraft](Dashboard-Minecraft-EN) (on other servers instead of "configure modules") |

![Dashboard overview with quick actions, key figures, trends and recent activity](images/dashboard/uebersicht.webp)

*Sample data: Dashboard overview with quick actions, key figures, trends and recent activity*

## Key figures

| Tile | What it shows |
|---|---|
| Mitglieder (members) | Current member count, below it "+N diese Woche" (joins in the last 7 days – only if the bot has almost all members cached) |
| Offene Tickets (open tickets) | Number of open tickets; click opens the ticket list |
| Moderation | Mod actions in the last 7 days (warnings, timeouts, kicks, bans …); click opens the case history |
| Minecraft | Players online and "x/y Server online" – only if the [Minecraft module](GrumpyMinecraft-EN) is on and servers are configured |
| Bot-Laufzeit (bot uptime) | Bot uptime and current gateway ping |

The number of running giveaways is shown as well.

## Entwicklung (trends)

The **Entwicklung** chart shows how your server is developing:

- Tabs **Aktivität** (activity), **Mitglieder** (members) and **Moderation**
- Time range **7**, **14**, **30** or **90 days** (default 30)
- Tiles **Beitritte (7 Tage)** (joins), **Austritte (7 Tage)** (leaves), **Befehle (7 Tage)** (commands), **Nachrichten (7 Tage)** (messages), each compared with the previous week and with a small sparkline
- "Mitglieder diese Woche" (members this week) as a change

![“Entwicklung” card with weekly tiles and a 30-day chart](images/dashboard/uebersicht-trends.webp)

*Sample data: “Entwicklung” card with weekly tiles and a 30-day chart*

![Key figures and trends on a smartphone](images/dashboard/mobil-trends.webp)

*Sample data: Key figures and trends on a smartphone*

### Where the numbers come from

Grumpy counts per server and day (UTC) while running:

| Value | What is counted |
|---|---|
| Joins / leaves | every member joining/leaving the server |
| Messages | messages from humans (bots do not count) |
| Commands | successfully executed slash commands |
| Members | member count at the time of saving |
| Moderation | from the case history (entries per day) |

The counters live in memory and are written to the database (table `DailyStat`) **every 5 minutes** and on a clean shutdown. If the bot crashes, at most the last few minutes are lost.

> Counting only runs while the dashboard is enabled. Right after setup it says "Noch keine Daten – die Zählung beginnt mit diesem Update." (no data yet) – the trends fill up day by day.

## Minecraft servers

If the [Minecraft module](GrumpyMinecraft-EN) is active, the overview on the **main server** lists all servers with their state (**Online**, **Offline**, **Startet** (starting), **Fährt herunter** (stopping), **Unbekannt** (unknown)) and player count. Details and controls: [Dashboard: Minecraft](Dashboard-Minecraft-EN).

## Letzte Aktivität (recent activity)

The last 20 events, newest first:

- Mod actions ("*moderator* · warn für *user*")
- Tickets opened and closed
- Giveaways started and ended
- Dashboard changes ("*name* hat im Dashboard *area* geändert") – see [audit log](Dashboard-Audit-Log-EN)

![“Letzte Aktivität” with tickets, moderation, giveaways and dashboard changes](images/dashboard/audit-aktivitaet.webp)

*Sample data: “Letzte Aktivität” with tickets, moderation, giveaways and dashboard changes*

You only see what you could see anyway: mod actions only with access to "Moderation und Fälle", tickets only with "Tickets", giveaways only with "Verlosungen", dashboard changes only as an administrator. Names are resolved, former members are marked. If nothing has happened yet: "Noch keine Aktivität — …" (no activity yet – new tickets, moderation actions, giveaways and dashboard changes appear here).

## Troubleshooting

**"+N diese Woche" is missing** – The bot has not cached enough members yet (e.g. shortly after startup on large servers). The number appears once at least 90 % are loaded.

**Trends stay empty** – The dashboard was off until now or has only just been enabled. Counting starts with the dashboard.

## See also

- [Dashboard – getting in & access](Dashboard-EN)
- [Settings](Dashboard-Settings-EN)
