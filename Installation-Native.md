# Installation ohne Container (nativ)

> 🇬🇧 [English version](Installation-Native-EN)

Grumpy läuft auch direkt mit Node.js auf einem Linux-Server – ohne Pelican und ohne Docker. Für den Dauerbetrieb liegt im Repo eine fertige **systemd-Unit** (`deploy/grumpy.service`) mit Absturz-Neustart und Schutzmaßnahmen.

Die Befehle auf dieser Seite sind genau so getestet (Debian/Ubuntu, als normaler Benutzer). Überblick über alle Wege: [Installation](Installation).

## Voraussetzungen

| Was | Prüfen mit | Details |
|---|---|---|
| Node.js **22 oder neuer** | `node -v` | z. B. über NodeSource oder die Paketquelle deiner Distribution |
| npm | `npm -v` | kommt mit Node |
| git | `git --version` | zum Holen und für die Commit-Anzeige im Dashboard |
| Schriftart | `ls /usr/share/fonts` | ohne Schrift bleiben Rang-, Level- und Willkommenskarten leer: `sudo apt install fonts-dejavu-core` |
| Build-Werkzeuge (nur falls nötig) | `gcc --version` | `sudo apt install build-essential python3` – nur wenn es für deine Node-Version kein fertiges Opus-Paket gibt und `npm ci` kompilieren will |
| ffmpeg | – | **nicht** nötig: `npm ci` lädt ein passendes ffmpeg mit (`ffmpeg-static`) |
| Discord-Bot | – | Anwendung, Intents, Einladung – siehe [Ersteinrichtung](First-Setup) |

> **Datenbank:** nur **SQLite**. Die Datei legt Grumpy selbst an.

Beim `npm ci` braucht der Server Internet: npm-Pakete sowie die Binärdateien für ffmpeg und Opus kommen von npm bzw. GitHub.

## Schritt für Schritt

Beispielpfade: Programm in `/opt/grumpycore`, Dienst-Benutzer `grumpy`. Andere Pfade gehen genauso – dann in der systemd-Unit mit anpassen.

**1. Eigenen Benutzer anlegen**

```bash
sudo useradd --system --create-home --home-dir /var/lib/grumpy --shell /usr/sbin/nologin grumpy
```

**2. Code holen**

```bash
sudo git clone <repo-url> /opt/grumpycore
sudo chown -R grumpy:grumpy /opt/grumpycore
```

Alle weiteren Schritte laufen **als `grumpy`**, nicht als root:

```bash
sudo -u grumpy -H bash
cd /opt/grumpycore
```

**3. Installieren und bauen**

```bash
npm ci                 # Abhängigkeiten, Prisma-Client, ffmpeg, Opus
npm run build          # TypeScript + Dashboard-Oberfläche
```

Der Build liest den Commit für die Versionsanzeige direkt aus Git. Hast du den Code **ohne** `.git` kopiert, vorher `echo <commit> > BUILD_COMMIT` (siehe [Update & Deploy](Update-and-Deploy#versionsanzeige-und-build_commit)).

**4. Ordner, `.env` und Config**

```bash
mkdir -p configs data logs cache
cp .env.example .env
chmod 600 .env
cp configs/config.example.yml configs/config.yml
```

In der `.env` die Datenbank in den Ordner `data/` legen und Token/Server eintragen:

```ini
DATABASE_PROVIDER=sqlite
DATABASE_URL="file:./data/grumpy.db"
DISCORD_TOKEN=dein-bot-token
GUILD_ID=123456789012345678
```

Token und `guildId` kannst du stattdessen auch in `configs/config.yml` eintragen – die Env-Variablen haben Vorrang. Oder du lässt beides leer: Dann öffnet der Bot beim Start den [Einrichtungsassistenten](Setup-Wizard) auf `http://<server>:3100/setup` (Code in `journalctl -u grumpy`). Alles Weitere: [Ersteinrichtung](First-Setup) und [Konfiguration](Configuration).

> **Warum `data/`?** Die systemd-Unit erlaubt Schreibzugriffe nur in `configs/`, `data/`, `logs/` und `cache/`. Eine Datenbank direkt im Programmordner könnte der Dienst nicht beschreiben.

**5. Datenbankschema anlegen**

```bash
npm run db:push
```

Erwartet: `SQLite database grumpy.db created at file:./data/grumpy.db` und `Your database is now in sync with your Prisma schema`. `db:push` liest dieselbe `.env` wie der Bot.

**6. Probestart im Terminal**

```bash
npm start
```

Erwartet: Startbanner `GrumpyCore v…`, `[database] Connected (sqlite)`, die Modul-YAMLs unter `configs/modules/` und am Ende `Grumpy Bot is ready.` Mit `stop` oder Strg+C beenden. Danach `exit` (zurück zu deinem Benutzer).

> Stimmt der Token nicht, bricht Grumpy mit `TokenInvalid: An invalid token was provided.` ab – Token prüfen.

## Dauerbetrieb mit systemd

**1. Unit installieren**

```bash
sudo cp /opt/grumpycore/deploy/grumpy.service /etc/systemd/system/grumpy.service
command -v node        # Pfad prüfen – steht in der Unit als /usr/bin/node
sudo systemd-analyze verify /etc/systemd/system/grumpy.service
sudo systemctl daemon-reload
sudo systemctl enable --now grumpy
journalctl -u grumpy -f
```

**2. Was die Unit macht**

| Einstellung | Wert | Wirkung |
|---|---|---|
| `User` / `Group` | `grumpy` | läuft nicht als root |
| `WorkingDirectory` | `/opt/grumpycore` | relative Pfade (`configs/`, `data/`, `logs/`) |
| `EnvironmentFile` | `/opt/grumpycore/.env` | Datenbank, Token, Dashboard-Secrets |
| `ExecStartPre` | `node scripts/db-push.js` | Datenbankschema vor jedem Start anwenden |
| `ExecStart` | `node build/index.js` | der Bot |
| `Restart` | `on-failure`, 10 s Pause | Neustart nach Absturz oder Gateway-Watchdog; nach 5 Fehlstarts in 10 min gibt systemd auf |
| `KillMode` / `TimeoutStopSec` | `mixed` / `20` | SIGTERM an Node, Grumpy fährt in ≤ 10 s herunter |
| `ProtectSystem` | `strict` | alles schreibgeschützt außer `ReadWritePaths` |
| `ReadWritePaths` | `configs data logs cache` | nur hier darf der Bot schreiben (Ordner müssen existieren) |
| weitere | `NoNewPrivileges`, `ProtectHome`, `PrivateTmp`, `PrivateDevices`, keine Capabilities … | `systemd-analyze security grumpy` ≈ 2.9 „OK“ |

`ExecStartPre` ruft bewusst `node scripts/db-push.js` statt `npm run db:push` auf: Das npm-Skript erzeugt zusätzlich den Prisma-Client neu und schreibt dabei in den Programmordner – das ist Teil des Updates (`npm run build`), nicht des Starts.

> Exit-Code 0 (z. B. nach `systemctl stop`, oder beim ersten Start mit `SETUP_WIZARD=false`) löst **keinen** Neustart aus.

### Alternative: pm2

Ohne systemd-Hardening, dafür schnell eingerichtet:

```bash
sudo npm install -g pm2
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && pm2 start build/index.js --name grumpy --kill-timeout 15000 && pm2 save'
sudo env PATH=$PATH pm2 startup systemd -u grumpy --hp /var/lib/grumpy
```

pm2 wendet das Datenbankschema nicht selbst an: nach jedem Update `npm run db:push`, dann `pm2 restart grumpy`. Der Bot liest die `.env` selbst.

## Dashboard hinter einem Reverse-Proxy

**1. `config.yml`**

```yaml
dashboard:
  enabled: true
  port: 3100
  host: "127.0.0.1"                     # nur lokal lauschen, der Proxy sitzt davor
  publicUrl: "https://dash.example.org"
  trustProxy: ["127.0.0.1", "::1"]      # Proxy auf demselben Server
```

Client-ID und -Secret am besten in die `.env` (`DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`).

**2. OAuth-Redirect** – im Discord Developer Portal unter *OAuth2 → Redirects* exakt `https://dash.example.org/auth/callback` eintragen.

**3. Proxy**

Caddy:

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

**4. Prüfen:** `curl -s http://127.0.0.1:3100/api/health` → `{"ok":true,"ready":true}`. Das Dashboard startet erst nach erfolgreichem Discord-Login. Details: [Dashboard](Dashboard).

## Radio & ffmpeg

Das [Radio](GrumpyMusic) nutzt das mitgelieferte ffmpeg aus `node_modules/ffmpeg-static` und Opus aus `@discordjs/opus`. Ein System-ffmpeg brauchst du nicht; soll trotzdem ein anderes genutzt werden, `FFMPEG_PATH=/usr/bin/ffmpeg` in die `.env`.

## Updates

```bash
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && cp data/grumpy.db data/grumpy.db.bak'
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && git pull && npm ci && npm run build'
sudo systemctl restart grumpy
journalctl -u grumpy -f          # auf "Grumpy Bot is ready." warten
```

- **Direkt nach dem Build neu starten.** `npm run build` ersetzt `build/`; bis zum Neustart liefert das Dashboard sonst eine weiße Seite.
- Das Schema wendet `ExecStartPre` beim Neustart an.
- `config.yml` musst du nicht anfassen – [Auto-Heal](Configuration#auto-heal) ergänzt neue Felder.
- Commit für die Versionsanzeige: kommt aus Git; ohne `.git` vorher `BUILD_COMMIT` schreiben.

## Backups

```bash
sudo systemctl stop grumpy
sudo tar czf /var/backups/grumpy-$(date +%F).tar.gz -C /opt/grumpycore data configs .env
sudo chmod 600 /var/backups/grumpy-$(date +%F).tar.gz
sudo systemctl start grumpy
```

Wiederherstellen: Dienst stoppen, Archiv nach `/opt/grumpycore` entpacken, `chown -R grumpy:grumpy` auf die Ordner, Dienst starten (das Schema wird beim Start angewendet). Mehr: [Backups & Logs](Backups-and-Logs).

## Logs

| Was | Befehl |
|---|---|
| Konsole live | `journalctl -u grumpy -f` |
| seit dem letzten Start | `journalctl -u grumpy -b` |
| Datei-Logs | `/opt/grumpycore/logs/latest.log` + gepackte ältere Läufe |
| Dienststatus | `systemctl status grumpy` |

## Fehlersuche

| Meldung / Symptom | Ursache | Lösung |
|---|---|---|
| `status=226/NAMESPACE` beim Start | ein Ordner aus `ReadWritePaths` fehlt | `mkdir -p configs data logs cache` im Programmordner |
| `EROFS: read-only file system` | der Bot will außerhalb von `configs/ data/ logs/ cache/` schreiben (z. B. `DATABASE_URL` oder `logging.dir` woanders) | Pfad in `data/` bzw. `logs/` legen oder `ReadWritePaths` erweitern |
| `status=203/EXEC` | Node liegt nicht unter `/usr/bin/node` | `command -v node` und `ExecStart`/`ExecStartPre` anpassen. Node aus nvm unter `/home` ist mit `ProtectHome=true` gesperrt – Node systemweit installieren |
| `TokenInvalid: An invalid token was provided` | Token falsch | `.env`/`config.yml` korrigieren |
| `Start request repeated too quickly` | 5 Fehlstarts in 10 min | Ursache beheben, dann `sudo systemctl reset-failed grumpy && sudo systemctl start grumpy` |
| Bot und `db:push` nutzen verschiedene Datenbanken | ältere Version: `db:push` las die `.env` nicht | aktuelle Version nutzen oder `DATABASE_URL` als echte Umgebungsvariable setzen |
| `npm ci`: `Failed to download ffmpeg … statusCode: 500` | GitHub hat die Datei kurz nicht geliefert | `npm ci` wiederholen |
| `npm ci`: Fehler beim Bauen von `@discordjs/opus` | kein fertiges Paket für deine Node-Version | `build-essential` und `python3` installieren, `npm ci` wiederholen |
| Karten ohne Text | keine Schriftart installiert | `sudo apt install fonts-dejavu-core`, neu starten |
| `EACCES` bei `npm ci` / Build | als root gebaut, Dateien gehören nicht `grumpy` | `sudo chown -R grumpy:grumpy /opt/grumpycore`, als `grumpy` wiederholen |
| Dashboard-Seite bleibt weiß | nach dem Build nicht neu gestartet | `sudo systemctl restart grumpy` |

Allgemeine Probleme: [Fehlersuche](Troubleshooting).

## Siehe auch

- [Installation](Installation) – alle Wege im Vergleich
- [Ersteinrichtung](First-Setup)
- [Konfiguration](Configuration)
- [Update & Deploy](Update-and-Deploy)
- [Backups & Logs](Backups-and-Logs)
- [Fehlersuche](Troubleshooting)
