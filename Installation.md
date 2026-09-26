# Installation

> 🇬🇧 [English version](Installation-EN)

Grumpy ist ein ganz normaler Node.js-Prozess. Du kannst ihn über ein **Pelican-Panel** (so läuft die Produktivinstanz), in einem eigenen **Docker**-Container oder **nativ** mit Node betreiben. Diese Seite zeigt alle drei Wege.

Danach geht es weiter mit der [Ersteinrichtung](First-Setup) (Discord-App, Intents, Einladungslink) und der [Konfiguration](Configuration).

## Voraussetzungen

| Was | Details |
|---|---|
| Node.js | **22 oder neuer** (`engines.node: ">=22.0.0"` in `package.json`). Das Pelican-Egg nutzt `nodejs_24` bzw. `nodejs_22`. |
| npm | kommt mit Node |
| Build-Werkzeuge | `build-essential` und `python3`, falls native Pakete (Opus, Canvas) neu gebaut werden müssen |
| Discord-Bot | Anwendung im Developer Portal mit Token – siehe [Ersteinrichtung](First-Setup) |
| Datenbank | SQLite – die Datei wird automatisch angelegt |
| RAM | ca. 512 MB reichen für einen Server; mit Dashboard, Radio und Bildkarten eher etwas mehr einplanen |

> **Datenbank:** Das Prisma-Schema kennt zwar `sqlite`, `mysql`/`mariadb` und `postgres`, die aktuelle Version bringt aber **nur den SQLite-Treiber** mit. Setzt du `DATABASE_PROVIDER` auf etwas anderes, bricht der Bot beim Start mit einer klaren Meldung ab. Nutze also `DATABASE_PROVIDER=sqlite`.

## Weg A – Pelican-Panel (Wings)

Empfohlen, wenn du schon ein Pelican-Panel betreibst: Du bekommst Konsole, Datei-Manager/SFTP, Ressourcenlimits und automatischen Neustart nach einem Absturz.

**1. Egg importieren.** Die Datei `pelican-egg.json` liegt im Repo. Im Panel unter *Eggs → Import* hochladen.

| Egg-Eigenschaft | Wert |
|---|---|
| Docker-Images | `ghcr.io/parkervcp/yolks:nodejs_24` (Standard), `…:nodejs_22` |
| Installer-Container | `ghcr.io/parkervcp/installers:debian` |
| Startbefehl | `npm ci --omit=dev` (nur wenn `node_modules` fehlt oder `package-lock.json` neuer ist) → `npm run db:push` → `node build/index.js` |
| „Gestartet“-Erkennung | Konsolenzeile `Grumpy Bot is ready` |
| Stopp | `^C` (SIGINT → sauberes Herunterfahren) |

**Egg-Variablen:**

| Variable | Standard | Bedeutung |
|---|---|---|
| `DISCORD_TOKEN` | – (Pflicht) | Bot-Token. Überschreibt `token` aus `config.yml`. |
| `GUILD_ID` | – (Pflicht) | ID deines Hauptservers. Überschreibt `guildId`. |
| `LANGUAGE` | `en` | Nur für die erste `config.yml`, die der Installer schreibt (`de` oder `en`). |
| `DATABASE_PROVIDER` | `sqlite` | Datenbank-Backend (aktuell nur `sqlite` lauffähig). |
| `DATABASE_URL` | `file:./database.sqlite` | Pfad bzw. Verbindungs-URL der Datenbank. |
| `NODE_ENV` | `production` | `development` schaltet ausführlichere Logs ein. |

**2. Dateien hochladen – vor der Installation.** Der Installer erkennt selbst, was du hochgeladen hast:

- ein Release-Archiv `grumpy-bot-*.tar.gz` (wird entpackt und gelöscht),
- einen fertigen Build (`build/index.js` vorhanden → nur Produktions-Abhängigkeiten),
- oder den Quellcode (`src/` + `package.json` → alle Abhängigkeiten installieren und bauen).

Ohne `package.json` bricht der Installer mit einem Hinweis ab.

**3. Installation ausführen.** Der Installer legt außerdem an:

- `configs/config.yml` aus den Variablen (nur wenn noch keine existiert),
- eine `.env` mit `DATABASE_PROVIDER`, `DATABASE_URL`, `NODE_ENV`,
- das Datenbankschema (`npm run db:push`).

**4. Server starten.** Beim ersten Start legt Grumpy alle Modul-YAMLs unter `configs/modules/` an und gibt eine Setup-Status-Tabelle aus. Weiter mit der [Ersteinrichtung](First-Setup).

> Die Installer-`config.yml` enthält noch `ownerIds: []`. Der Schlüssel wird nicht mehr verwendet und beim Start automatisch entfernt (Auto-Heal, siehe [Konfiguration](Configuration#auto-heal)).

## Weg B – Docker (ohne Panel)

Im Repo gibt es kein offizielles Dockerfile. Ein schlichtes Node-Image reicht:

```dockerfile
FROM node:22-slim
RUN apt-get update && apt-get install -y --no-install-recommends build-essential python3 ca-certificates \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
ENV DATABASE_PROVIDER=sqlite DATABASE_URL=file:./data/grumpy.db NODE_ENV=production
CMD ["sh", "-c", "npm run db:push && node build/index.js"]
```

```bash
docker build -t grumpycore .
docker run -d --name grumpycore --restart unless-stopped \
  -e DISCORD_TOKEN=… -e GUILD_ID=… \
  -v grumpy-configs:/app/configs \
  -v grumpy-data:/app/data \
  -v grumpy-logs:/app/logs \
  -p 127.0.0.1:3100:3100 \
  grumpycore
```

Wichtig:

- **Volumes** für `configs/`, die Datenbank und `logs/` sind Pflicht, sonst sind Einstellungen und Daten nach dem nächsten `docker run` weg.
- `--restart unless-stopped` ersetzt den Absturz-Neustart von Wings. Grumpy beendet sich bei nicht behebbaren Fehlern bewusst (siehe [Fehlersuche](Troubleshooting)).
- Port `3100` brauchst du nur, wenn du das [Dashboard](Dashboard) nutzt. Veröffentliche ihn nur lokal und leg einen Reverse-Proxy mit TLS davor.
- Beim ersten Start ohne `configs/config.yml` schreibt Grumpy eine Vorlage und beendet sich mit Exit-Code 0. Mit `--restart unless-stopped` startet Docker ihn nicht neu – trag die Werte ein und starte den Container selbst.

## Weg C – Nativ (systemd, pm2 …)

```bash
git clone <repo-url> grumpycore
cd grumpycore
npm ci                 # installiert alles und generiert das Prisma-Schema
npm run build          # TypeScript + Dashboard-Oberfläche bauen
npm run db:push        # Datenbankschema anlegen/aktualisieren
npm start              # erster Start: schreibt configs/config.yml und beendet sich
```

Dann `configs/config.yml` ausfüllen ([Ersteinrichtung](First-Setup)) und erneut `npm start`.

**Für den Dauerbetrieb** brauchst du einen Supervisor, der den Prozess nach einem gewollten Exit neu startet.

systemd (`/etc/systemd/system/grumpycore.service`):

```ini
[Unit]
Description=GrumpyCore Discord Bot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/grumpycore
Environment=NODE_ENV=production
ExecStart=/usr/bin/node build/index.js
Restart=on-failure
RestartSec=5
User=grumpycore

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now grumpycore
journalctl -u grumpycore -f
```

pm2:

```bash
pm2 start build/index.js --name grumpycore
pm2 save && pm2 startup
```

## npm-Skripte

| Skript | Was es tut |
|---|---|
| `npm run build` | Alles neu bauen: `build/` leeren, Prisma-Client generieren, TypeScript kompilieren, YAML/JSON kopieren, Dashboard-UI bauen |
| `npm start` | Startet `build/index.js` |
| `npm run dev` | Entwicklung mit Hot-Reload (`tsx watch`) |
| `npm run dev:ui` | Vite-Dev-Server für die Dashboard-Oberfläche (Proxy auf den Bot, Port 3100) |
| `npm run build:ui` | Nur die Dashboard-Oberfläche bauen |
| `npm run db:push` | Schema aus `prisma/schema.template.prisma` erzeugen und auf die DB anwenden – nach jedem Update |
| `npm run db:generate` | Nur Prisma-Client generieren |
| `npm run db:studio` | Prisma Studio (DB-Browser) öffnen |
| `npm test` | Test-Suite (Vitest) |

## Konsole

In der Pelican-Konsole oder in einem echten Terminal (TTY) versteht Grumpy:

| Eingabe | Wirkung |
|---|---|
| `stop`, `exit`, `quit` | Sauber herunterfahren |
| `help`, `?` | Liste der Konsolenbefehle |

Ohne TTY (systemd, pm2, Docker ohne `-it`) ist die Konsoleneingabe aus. Dann stoppst du mit SIGTERM (`systemctl stop`, `docker stop`, `pm2 stop`).

## Siehe auch

- [Ersteinrichtung](First-Setup)
- [Konfiguration](Configuration)
- [Update & Deploy](Update-and-Deploy)
- [Backups & Logs](Backups-and-Logs)
