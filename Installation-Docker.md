# Installation mit Docker

> 🇬🇧 [English version](Installation-Docker-EN)

Grumpy bringt ein eigenes `Dockerfile` und ein Beispiel `docker-compose.yml` mit. Damit läuft der Bot ohne Pelican-Panel in einem Container – mit festen Volumes für Einstellungen, Datenbank und Logs und automatischem Neustart.

Die Befehle auf dieser Seite sind genau so getestet. Überblick über alle Wege: [Installation](Installation).

## Voraussetzungen

| Was | Details |
|---|---|
| Docker | Docker Engine mit **Compose v2** (`docker compose version`) |
| Speicher | ca. **800 MB** für das fertige Image, beim Bauen zusätzlich ca. 1,5 GB für die Build-Stufe |
| RAM | ca. 512 MB für einen Server; mit Dashboard, Radio und Bildkarten etwas mehr |
| Internet beim Bauen | `npm ci` lädt Pakete sowie die Binärdateien für ffmpeg und Opus von GitHub |
| Discord-Bot | Anwendung mit Token, Intents und Einladung – siehe [Ersteinrichtung](First-Setup) |

> **Datenbank:** Grumpy läuft nur mit **SQLite**. Die Datei liegt im Volume `/app/data`.

## Was im Image steckt

| Punkt | Wert |
|---|---|
| Basis | Build: `node:24-trixie` · Laufzeit: `node:24-trixie-slim` (Node 22 geht per `--build-arg NODE_VERSION=22`) |
| Benutzer | `node` (UID 1000) – **nicht** root |
| Arbeitsordner | `/app` |
| Volumes | `/app/configs` (Einstellungen), `/app/data` (Datenbank), `/app/logs` (Datei-Logs) |
| Datenbank | `DATABASE_URL=file:/app/data/grumpy.db` |
| Port | `3100` – nur fürs [Dashboard](Dashboard) |
| Start | Schreibrechte prüfen → Datenbankschema anwenden (`db push`) → `node build/index.js` |
| Stoppen | `docker stop` schickt SIGTERM direkt an Node → sauberes Herunterfahren (max. 10 s) |
| Healthcheck | Dashboard an: `GET /api/health` muss `ok` und `ready` melden · Dashboard aus: Prozess-Check |
| Extras | Schriftart für Rang-, Level- und Willkommenskarten; ffmpeg fürs Radio ist dabei |

## Schritt für Schritt

**1. Code holen**

```bash
git clone <repo-url> grumpycore
cd grumpycore
```

**2. `.env` anlegen**

```bash
cp .env.example .env
```

Trag mindestens das hier ein (Rest kann leer bleiben):

```ini
DISCORD_TOKEN=dein-bot-token
GUILD_ID=123456789012345678
```

`DATABASE_PROVIDER` und `DATABASE_URL` aus der `.env` spielen im Container keine Rolle – `docker-compose.yml` setzt sie fest auf den Pfad im Volume.

**3. Bauen und starten**

```bash
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
docker compose logs -f
```

`BUILD_COMMIT` sorgt dafür, dass das Dashboard unten links Version **und** Commit zeigt – im Container gibt es kein `.git`.

**4. Was beim ersten Start passiert**

| Start | Log | Bedeutung |
|---|---|---|
| 1. | `SQLite database grumpy.db created at file:/app/data/grumpy.db` | Datenbank im Volume angelegt |
| 1. | Kasten `Grumpy — first-time setup` mit `Setup code: …` | nur ohne Token/Server-ID: [Einrichtungsassistent](Setup-Wizard) wartet auf `http://localhost:3100/setup` |
| 1. | `[config] auto-healed configs/config.yml — …` | fehlende Schalter ergänzt ([Auto-Heal](Configuration#auto-heal)) |
| 1. | `[database] Connected (sqlite)` · `Grumpy Bot is ready.` | Bot ist online |

Mit `DISCORD_TOKEN` und `GUILD_ID` in der `.env` startet der Bot sofort. Ohne sie öffnest du den Assistenten, auf einem entfernten Server per SSH-Tunnel: `ssh -L 3100:127.0.0.1:3100 user@server`, dann `http://localhost:3100/setup`. Nach dem Speichern läuft der Bot ohne Neustart weiter.

**5. Einstellungen anpassen** – weiter mit der [Ersteinrichtung](First-Setup) (Kanäle, Rollen) und der [Konfiguration](Configuration). Das meiste geht bequem im [Dashboard](Dashboard). Direkt an der Datei:

```bash
docker compose cp grumpy:/app/configs/config.yml ./config.yml
# config.yml bearbeiten …
docker compose cp ./config.yml grumpy:/app/configs/config.yml
docker compose run --rm --no-deps --user root --entrypoint chown grumpy -R node:node /app/configs
docker compose restart grumpy
```

> **Wichtig:** `docker compose cp` legt die Datei als `root` an. Ohne das `chown` kann Grumpy die Datei nicht mehr selbst ändern (Auto-Heal, `/settings`, Dashboard).

## Volumes und Dateirechte

Standard sind **benannte Volumes** (`grumpy-configs`, `grumpy-data`, `grumpy-logs`). Docker übernimmt dabei die Rechte aus dem Image – das funktioniert ohne weiteres Zutun, auch mit `userns-remap`.

Lieber **Ordner auf dem Host** (Bind-Mounts)? Dann die drei Zeilen in `docker-compose.yml` tauschen und die Ordner vorher dem Container-Benutzer geben:

```bash
mkdir -p configs data logs
sudo chown -R 1000:1000 configs data logs
```

| Docker-Daemon | UID auf dem Host |
|---|---|
| normal | `1000` |
| mit `userns-remap` | Basis aus `/etc/subuid` (Zeile `dockremap`) + 1000, meist **`101000`** |

Stimmen die Rechte nicht, bricht der Container sofort mit einer klaren Meldung ab:

```text
[entrypoint] ❌ /app/configs is not writable for UID 1000.
```

## Konfiguration & Umgebungsvariablen

| Variable | Wo | Bedeutung |
|---|---|---|
| `DISCORD_TOKEN` | `.env` | Überschreibt `token` aus `config.yml` |
| `GUILD_ID` | `.env` | Überschreibt `guildId` |
| `DASHBOARD_CLIENT_ID` / `DASHBOARD_CLIENT_SECRET` / `DASHBOARD_SESSION_SECRET` | `.env` | Dashboard-Secrets, haben Vorrang vor `config.yml` |
| `DATABASE_URL` | `docker-compose.yml` | fest `file:/app/data/grumpy.db` |
| `CONFIG_DIR` | `docker-compose.yml` | fest `/app/configs` |
| `BUILD_COMMIT` | Shell beim Bauen | Commit für die Versionsanzeige |
| `SKIP_DB_PUSH=1` | optional | Schema beim Start **nicht** anwenden (nur zur Fehlersuche) |

Alle weiteren Einstellungen stehen in `config.yml` – siehe [Konfiguration](Configuration).

## Dashboard hinter einem Reverse-Proxy

Im Compose-Beispiel ist der Port **nur an `127.0.0.1`** gebunden: `127.0.0.1:3100:3100`. Von außen erreichbar wird das Dashboard nur über einen Reverse-Proxy mit TLS.

**1. `config.yml`**

```yaml
dashboard:
  enabled: true
  port: 3100
  host: "0.0.0.0"                       # im Container nötig, sonst erreicht ihn Docker nicht
  publicUrl: "https://dash.example.org"
  trustProxy: ["172.20.0.1"]            # Beispiel – Gateway deines Compose-Netzes, siehe unten
```

Client-ID und -Secret am besten per `.env` (`DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`).

**2. OAuth-Redirect** – im Discord Developer Portal unter *OAuth2 → Redirects* exakt `https://dash.example.org/auth/callback` eintragen (`<publicUrl>/auth/callback`).

**3. `trustProxy` richtig setzen.** Ein Proxy auf dem Host erreicht den Container über das **Gateway des Docker-Netzes** – diese Adresse sieht Grumpy als Absender. So findest du sie:

```bash
docker network inspect grumpycore_default -f '{{(index .IPAM.Config 0).Gateway}}'
```

(`grumpycore` = Name deines Projektordners.) Genau diese Adresse gehört in `trustProxy`. Steht dort die falsche, sieht Grumpy in Logs und Rate-Limits nur das Gateway statt der echten Besucher-IP.

**4. Proxy**

Caddy (setzt TLS und `X-Forwarded-For` automatisch):

```caddyfile
dash.example.org {
    reverse_proxy 127.0.0.1:3100
}
```

nginx:

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name dash.example.org;
    ssl_certificate     /etc/letsencrypt/live/dash.example.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/dash.example.org/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**5. Prüfen**

```bash
curl -s https://dash.example.org/api/health    # {"ok":true,"ready":true}
docker compose ps                               # STATUS … (healthy)
```

> Das Dashboard startet **erst nach erfolgreichem Discord-Login**. Mit falschem Token ist `/api/health` nicht erreichbar und der Container bleibt `unhealthy`.

## Radio & ffmpeg

Für das [Radio](GrumpyMusic) braucht Grumpy ffmpeg und Opus. Beides steckt im Image (`ffmpeg-static`, `@discordjs/opus`); ein System-ffmpeg brauchst du nicht. Willst du trotzdem ein anderes ffmpeg nutzen, setz `FFMPEG_PATH` auf dessen Pfad.

## Updates

```bash
cd grumpycore
git pull
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
docker compose logs -f          # auf "Grumpy Bot is ready." warten
```

- Das Datenbankschema wird bei jedem Start automatisch angewendet.
- `config.yml` musst du nicht anfassen – [Auto-Heal](Configuration#auto-heal) ergänzt neue Felder.
- `up -d --build` ersetzt den Container immer durch einen neuen. Damit ist auch der nötige Neustart nach einem reinen Dashboard-Update erledigt (siehe [Update & Deploy](Update-and-Deploy)).
- Alte Images aufräumen: `docker image prune`.

## Backups

Vorher stoppen, dann Datenbank und Einstellungen herauskopieren:

```bash
B=./backup-$(date +%F) && mkdir -p "$B"
docker compose stop grumpy
docker compose cp grumpy:/app/data    "$B/data"
docker compose cp grumpy:/app/configs "$B/configs"
docker compose start grumpy
chmod -R go-rwx "$B"                    # enthält Token und Secrets
```

Zurückspielen: Container stoppen, Dateien mit `docker compose cp` zurückkopieren, `chown` wie oben unter Schritt 5, starten. Mehr dazu: [Backups & Logs](Backups-and-Logs).

## Logs

| Was | Befehl |
|---|---|
| Konsole live | `docker compose logs -f` |
| Letzte 200 Zeilen | `docker compose logs --tail 200` |
| Datei-Logs | im Volume `grumpy-logs`: `latest.log` + gepackte ältere Läufe |
| Health-Status | `docker inspect grumpycore --format '{{json .State.Health}}'` |

Die Konsoleneingabe (`stop`, `help`) ist im Container aus – gestoppt wird mit `docker compose stop`.

## Fehlersuche

| Meldung / Symptom | Ursache | Lösung |
|---|---|---|
| `[entrypoint] ❌ /app/… is not writable for UID 1000` | Bind-Mount gehört root | `chown -R 1000:1000` bzw. `101000:101000` mit `userns-remap` (siehe oben) |
| Container startet immer wieder, Log: `TokenInvalid: An invalid token was provided` | Token falsch | `.env`/`config.yml` korrigieren, `docker compose up -d`. Docker wartet zwischen den Versuchen immer länger (bis 1 min). |
| Container läuft, Bot kommt aber nicht online, Log zeigt `Setup code` | Token/Server-ID fehlen, [Einrichtungsassistent](Setup-Wizard) wartet | Assistent öffnen (SSH-Tunnel) oder `.env` ausfüllen und `docker compose up -d` |
| `[schema-engine] error: Error: kill EACCES` beim Start | Prisma will seinen Hilfsprozess beenden, AppArmor verbietet das im Container | harmlos, direkt danach folgt `in sync` |
| `unhealthy`, obwohl der Bot läuft | Dashboard an, aber nicht gestartet (Login fehlgeschlagen oder `[dashboard] enabled but not started`) | Log prüfen, Client-ID/Secret setzen |
| `npm ci` bricht beim Bauen ab: `Failed to download ffmpeg … statusCode: 500` | GitHub hat die Binärdatei kurz nicht geliefert | Build einfach wiederholen |
| Grumpy kann `config.yml` nicht speichern | Datei per `docker compose cp` als root angelegt | `chown`-Befehl aus Schritt 5 |
| Dashboard-Seite bleibt weiß | alter Container mit neuen Assets | `docker compose up -d --build` (neuer Container) |
| Besucher-IP im Log ist immer `172.x.0.1` | `trustProxy` passt nicht zum Gateway | Gateway ermitteln und eintragen (siehe oben) |

Allgemeine Probleme: [Fehlersuche](Troubleshooting).

## Ohne Compose

```bash
docker build --build-arg BUILD_COMMIT=$(git rev-parse --short HEAD) -t grumpycore .
docker run -d --name grumpycore --restart unless-stopped \
  --env-file .env \
  -e DATABASE_PROVIDER=sqlite -e DATABASE_URL=file:/app/data/grumpy.db \
  -v grumpy-configs:/app/configs -v grumpy-data:/app/data -v grumpy-logs:/app/logs \
  -p 127.0.0.1:3100:3100 --stop-timeout 20 \
  grumpycore
```

> Die beiden `-e` sind wichtig: `docker run --env-file` übernimmt Anführungszeichen wörtlich und würde sonst `DATABASE_URL="file:./grumpy.db"` aus der `.env` in den schreibgeschützten Programmordner zeigen lassen. `-e` hat Vorrang vor `--env-file`.

## Siehe auch

- [Installation](Installation) – alle Wege im Vergleich
- [Ersteinrichtung](First-Setup)
- [Konfiguration](Configuration)
- [Update & Deploy](Update-and-Deploy)
- [Backups & Logs](Backups-and-Logs)
- [Fehlersuche](Troubleshooting)
