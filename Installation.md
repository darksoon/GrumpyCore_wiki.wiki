# Installation & Deployment

GrumpyCore ist ein normaler Node.js/TypeScript-Prozess — Pelican/Wings ist der Weg, auf dem wir selbst produktiv laufen, aber **keine Voraussetzung**. Diese Seite deckt drei Wege ab: Pelican Panel (Wings), Docker (eigenständig) und native Installation (direkt mit Node, z.B. via systemd/pm2).

## Voraussetzungen (alle Wege)

- **Node.js 22+** (`"engines": {"node": ">=22.0.0"}` in `package.json`)
- Discord Bot Token ([Developer Portal](https://discord.com/developers/applications))
- Bot mit: **Presence Intent**, **Server Members Intent**, **Message Content Intent**
- Datenbank — **Default SQLite** (kein Setup nötig, Datei wird automatisch angelegt). Optional: MySQL / MariaDB / PostgreSQL

---

## Schritt 1 — Discord Bot erstellen (für alle Wege gleich)

1. [discord.com/developers/applications](https://discord.com/developers/applications) → **New Application**
2. Links auf **Bot** → **Add Bot**
3. **Public Bot** deaktivieren
4. Alle drei Intents aktivieren (Presence, Server Members, Message Content)
5. **Token** kopieren

---

## Weg A — Pelican Panel (Wings)

So läuft unsere eigene Produktivinstanz. Empfohlen, wenn du ohnehin ein Pelican-Panel für Game-/Bot-Server betreibst — bringt Konsolen-Zugriff, automatischen Neustart bei Absturz, Ressourcen-Limits und SFTP-Zugriff auf die Dateien gratis mit.

**Egg:** `pelican-egg.json` (im GrumpyCore-Repo)

```
Docker Image:  ghcr.io/parkervcp/yolks:nodejs_24
Startup:       npm ci --omit=dev (nur falls package-lock.json neuer als node_modules)
               && npm run db:push
               && node build/index.js
RAM:           512 MB empfohlen
```

**Umgebungsvariablen im Pelican Panel (alle optional):**

| Variable | Default | Beschreibung |
|---|---|---|
| `DATABASE_PROVIDER` | `sqlite` | `sqlite` / `mysql` / `mariadb` / `postgres` |
| `DATABASE_URL` | `file:./grumpy.db` | Verbindungs-URL — Fallback auf SQLite, keine `.env` nötig |

> Eine `.env`-Datei ist **nicht erforderlich**. Token, guildId, Channels und Rollen liegen alle in `configs/config.yml`.

**Dateien hochladen** (per SFTP oder Panel-Dateimanager):

```
build/        ← kompilierter Bot-Code (npm run build lokal, dann hochladen)
index.js      ← Root-Einstiegspunkt (lädt build/index.js)
package.json
package-lock.json
prisma/       ← Datenbank-Schema
scripts/      ← prisma-setup.js
```

> `configs/` und `grumpy.db` werden beim ersten Start automatisch erstellt.

**Neustart nach Absturz:** Wings' Crash-Handler erkennt einen beendeten Prozess automatisch und startet neu (kein festes Zeitfenster, rein event-getrieben). Zusätzlich hat der Bot selbst seit Juli 2026 eine Self-Recovery für transiente Discord-Gateway-Fehler eingebaut — siehe [Resilienz & Absturzverhalten](#resilienz--absturzverhalten) unten.

---

## Weg B — Docker (eigenständig, ohne Panel)

Es gibt **kein offizielles Dockerfile im Repo** — GrumpyCore ist bewusst ein reiner Node-Prozess ohne Docker-Zwang. Wer trotzdem containerisieren will, kann ein generisches Node-Image nehmen:

```dockerfile
FROM node:22-slim
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY . .
RUN npm run build

VOLUME ["/app/configs", "/app/database.sqlite", "/app/logs"]

CMD ["node", "build/index.js"]
```

```bash
docker build -t grumpycore .
docker run -d \
  --name grumpycore \
  --restart unless-stopped \
  -v grumpycore-configs:/app/configs \
  -v grumpycore-data:/app \
  grumpycore
```

**Wichtige Punkte:**
- `--restart unless-stopped` (oder `always`) ist hier das Äquivalent zu Wings' Crash-Handler — ohne das bleibt der Container nach einem fatalen Fehler einfach tot.
- Volumes für `configs/` (Settings) und die SQLite-Datei/`database.sqlite` sind Pflicht, sonst sind Config und Daten nach jedem `docker run` weg.
- Token/guildId/Channels/Rollen gehören in `configs/config.yml`, nicht in Docker-Umgebungsvariablen — außer `DATABASE_PROVIDER`/`DATABASE_URL` bei MySQL/MariaDB/PostgreSQL (siehe `.env.example` im Repo).
- Bei mehreren Docker-Hosts/Compose: SQLite ist nicht netzwerkfähig — bei verteiltem Setup MySQL/PostgreSQL über `DATABASE_URL` nutzen.

---

## Weg C — Native Installation (bare Node, z.B. systemd/pm2)

Für eigene Server ohne Panel und ohne Docker — direkt mit Node.js.

```bash
git clone <repo-url>
cd GrumpyCore

# 1. Dependencies installieren
npm install

# 2. Build + DB-Schema
npm run build
npm run db:push

# 3. Erster Start — erstellt configs/config.yml
npm start
# Token, guildId, Channels, Rollen eintragen → Bot neu starten
```

**Ohne Supervisor** (`node build/index.js` direkt im Terminal/`nohup`): Der Bot übersteht seit Juli 2026 transiente Discord-Gateway-Fehler von selbst (siehe unten), aber bei einem **echten** fatalen Fehler (z.B. Datenbankverbindung komplett weg, Bug) beendet er sich weiterhin per `process.exit(1)` — und bleibt dann tot, wenn nichts ihn neu startet. Für Dauerbetrieb daher einen Supervisor nutzen:

**Mit systemd** (`/etc/systemd/system/grumpycore.service`):

```ini
[Unit]
Description=GrumpyCore Discord Bot
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/grumpycore
ExecStart=/usr/bin/node build/index.js
Restart=on-failure
RestartSec=5
User=grumpycore

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now grumpycore
sudo journalctl -u grumpycore -f   # Live-Logs
```

**Mit pm2:**

```bash
npm install -g pm2
pm2 start build/index.js --name grumpycore
pm2 save
pm2 startup   # richtet Autostart beim Boot ein
```

**Console-Commands** (`stop` / `exit` / `quit` / `help`) funktionieren nur in einer echten TTY-Session — bei systemd/pm2 (kein TTY) sind sie automatisch deaktiviert, Stop läuft dann über `systemctl stop` / `pm2 stop` (sendet SIGTERM → gracefully shutdown, siehe unten).

---

## Resilienz & Absturzverhalten

Unabhängig vom Deployment-Weg gilt seit Juli 2026:

**Transiente Gateway-5xx-Fehler (z.B. Cloudflare 521) sind kein Absturzgrund mehr.** Wenn Discords Gateway kurz hinter Cloudflare hängt, wirft die WebSocket-Bibliothek einen `Unexpected server response: 5xx`-Fehler, bevor discord.js ihn normal abfangen kann. Der Bot erkennt dieses Muster jetzt selbst und:
1. loggt + alarmiert (Crash-Webhook), aber beendet sich **nicht** sofort
2. versucht selbstständig neu zu verbinden (`client.destroy()` + `client.login()`), mit Backoff (5s → 15s → 30s → 60s → 120s)
3. erst wenn **alle** Versuche über ~4 Minuten fehlschlagen, beendet er sich doch (`process.exit(1)`)

Das heißt: **auch ohne Wings/pm2/systemd** übersteht der Bot diese Art von Störung von selbst. Für alle anderen fatalen Fehler (echte Bugs, DB weg, etc.) gilt weiterhin: Prozess beendet sich, und ein Supervisor (Wings-Crash-Handler, `--restart unless-stopped`, systemd `Restart=on-failure`, pm2) muss ihn neu starten — ohne einen von denen bleibt der Bot nach einem echten Crash tot.

**Graceful Shutdown** (alle Wege):
- SIGTERM (Pelican „Stop"-Button, `docker stop`, `systemctl stop`, `pm2 stop`) → sauberer Shutdown
- Ctrl-C im Terminal → SIGINT → derselbe Flow
- 10s Timeout-Fallback, zweites Signal erzwingt sofortigen Exit
- Step-by-step Shutdown-Logging in der Konsole

---

## Erster Start (alle Wege)

1. Bot starten — Prisma generiert das Schema und migriert die Datenbank
2. Beim ersten Start zeigt der Bot eine Setup-Status-Tabelle:

```
═══════════════════════════════════════════════════════
  GrumpyCore — Setup Status
═══════════════════════════════════════════════════════
  ✅ Connected to: Minetechworld.de (13 members)

  Modules:    welcome 🟢  mod 🟢  tickets 🟢  news 🟢

  Channels:   ✅ welcome ✅ verify ✅ mod-log ✅ alert
              ✅ staff   ✅ ticket-log ✅ news

  Roles:      ✅ unverified ✅ member  ✅ support

  Panels deployed:
    ✅ verify-panel    msg 1234...
    ✅ support         msg 5678...
═══════════════════════════════════════════════════════
```

3. Fehlende IDs in `configs/config.yml` eintragen → [[Configuration]]
4. Bot **neu starten**
5. Verify- und Ticket-Panel werden **automatisch** in den konfigurierten Channels gepostet — keine `/welcome setup-verify` oder `/tickets setup-panel` mehr nötig

> Wird ein gespeichertes Panel gelöscht, erkennt der Bot das beim nächsten Start und postet das Panel neu. Manuelles Re-Deploy via `/welcome setup-verify` / `/tickets setup-panel` bleibt verfügbar.

> **Upgrade-Hinweis:** Beim Update auf eine neuere Bot-Version musst du `configs/config.yml` nicht manuell anpassen. Der Config Auto-Heal fügt fehlende Addon-Toggles und Channel-Felder beim Start automatisch hinzu und entfernt deprecated Sections (z.B. `message-ids:`). Werte und Kommentare bleiben erhalten — siehe [[Configuration]].

---

## Per-Guild Slash-Commands

Alle Commands werden nur für die in `guildId` konfigurierte Gilde registriert — **Updates sind sofort aktiv**, kein 1h-Cache. Beim allerersten Start gibt es einen einmaligen Migrations-Schritt (~20s), der alte global registrierte Commands löscht.

---

## Bot einladen

```
https://discord.com/api/oauth2/authorize?client_id=BOT_ID&permissions=8&scope=applications.commands%20bot
```
`BOT_ID` = Application-ID aus dem Developer Portal
