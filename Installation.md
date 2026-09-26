# Installation

> 🇬🇧 [English version](Installation-EN)

Grumpy ist ein ganz normaler Node.js-Prozess. Du kannst ihn über ein **Pelican-Panel** (so läuft die Produktivinstanz), in einem eigenen **Docker**-Container oder **nativ** mit Node betreiben. Diese Seite vergleicht sie und beschreibt das Pelican-Panel im Detail.

Danach geht es weiter mit dem **[Einrichtungsassistenten](Setup-Wizard)** im Browser, der Token, Intents, Server und Dashboard ohne Config-Bearbeitung einrichtet, oder klassisch mit der [Ersteinrichtung](First-Setup) per Datei.

## Welcher Weg passt?

| | Pelican-Panel | Docker | Nativ (systemd) |
|---|---|---|---|
| Anleitung | [unten](#weg-a--pelican-panel-wings) | [Installation mit Docker](Installation-Docker) | [Installation ohne Container](Installation-Native) |
| Du brauchst | Pelican-Panel + Wings | Docker Engine + Compose v2 | Node.js 22+, git |
| Neustart nach Absturz | Wings | `restart: unless-stopped` | `Restart=on-failure` |
| Datenbankschema beim Start | Startbefehl (`npm run db:push`) | Entrypoint | `ExecStartPre` |
| Konsole (`stop`, `help`) | ja | nein – `docker compose stop` | nein – `systemctl stop` |
| Isolation | Container | Container, läuft nicht als root | eigener Benutzer, Dateisystem schreibgeschützt außer Datenordnern |
| Update | Dateien hochladen, Neustart | `git pull` + `docker compose up -d --build` | `git pull`, `npm ci`, `npm run build`, Neustart |
| Gut für | vorhandenes Panel, Web-Konsole, SFTP | einfache Server ohne Panel | volle Kontrolle, kein Docker |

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
| `DISCORD_TOKEN` | – (optional) | Bot-Token. Überschreibt `token` aus `config.yml`. Leer lassen → [Einrichtungsassistent](Setup-Wizard). |
| `GUILD_ID` | – (optional) | ID deines Hauptservers. Überschreibt `guildId`. Leer lassen → Server im Assistenten wählen. |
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

**4. Server starten.** Fehlen Token oder Server-ID, zeigt die Konsole Adresse und Code des [Einrichtungsassistenten](Setup-Wizard): `http://<IP der Allocation>:<Port>/setup`. Sonst legt Grumpy alle Modul-YAMLs unter `configs/modules/` an und gibt eine Setup-Status-Tabelle aus. Weiter mit der [Ersteinrichtung](First-Setup).

> Die Installer-`config.yml` enthält noch `ownerIds: []`. Der Schlüssel wird nicht mehr verwendet und beim Start automatisch entfernt (Auto-Heal, siehe [Konfiguration](Configuration#auto-heal)).

## Weg B – Docker

Im Repo liegen `Dockerfile`, `docker-compose.yml` und ein Entrypoint: Multi-Stage-Build mit Node 24, der Bot läuft als Benutzer `node`, Volumes für `configs/`, Datenbank und `logs/`, Healthcheck über `/api/health`.

```bash
cp .env.example .env                  # DISCORD_TOKEN/GUILD_ID eintragen – oder leer lassen (Assistent)
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
```

Schritt für Schritt mit Dateirechten, Reverse-Proxy, Updates und Fehlersuche: **[Installation mit Docker](Installation-Docker)**.

> Beim ersten Start ohne Token/Server-ID öffnet Grumpy den [Einrichtungsassistenten](Setup-Wizard): im Beispiel-Compose unter `http://localhost:3100/setup`, von deinem PC aus per SSH-Tunnel. Der Code steht in `docker compose logs`. Mit Token und Server aus der `.env` geht es direkt los.

## Weg C – Nativ (systemd, pm2 …)

```bash
npm ci && npm run build
mkdir -p configs data logs cache
cp .env.example .env                  # DATABASE_URL="file:./data/grumpy.db"
npm run db:push
npm start                             # Probestart
```

Für den Dauerbetrieb liegt `deploy/grumpy.service` im Repo (eigener Benutzer, Schema vor jedem Start, Absturz-Neustart, `ProtectSystem=strict`). Schritt für Schritt inklusive pm2-Alternative: **[Installation ohne Container](Installation-Native)**.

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

- [Installation mit Docker](Installation-Docker)
- [Installation ohne Container](Installation-Native)
- [Ersteinrichtung](First-Setup)
- [Konfiguration](Configuration)
- [Update & Deploy](Update-and-Deploy)
- [Backups & Logs](Backups-and-Logs)
