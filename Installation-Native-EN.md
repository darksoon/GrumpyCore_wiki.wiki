# Installation without containers (native)

> 🇩🇪 [Deutsche Version](Installation-Native)

Grumpy also runs directly with Node.js on a Linux server – no Pelican, no Docker. For permanent operation the repository contains a ready-made **systemd unit** (`deploy/grumpy.service`) with crash restarts and hardening.

The commands on this page were tested exactly as shown (Debian/Ubuntu, as a regular user). Overview of all options: [Installation](Installation-EN).

## Requirements

| What | Check with | Details |
|---|---|---|
| Node.js **22 or newer** | `node -v` | e.g. via NodeSource or your distribution's packages |
| npm | `npm -v` | ships with Node |
| git | `git --version` | to fetch the code and for the commit in the dashboard |
| Font | `ls /usr/share/fonts` | without a font, rank, level and welcome cards stay empty: `sudo apt install fonts-dejavu-core` |
| Build tools (only if needed) | `gcc --version` | `sudo apt install build-essential python3` – only if there is no prebuilt Opus package for your Node version and `npm ci` wants to compile |
| ffmpeg | – | **not** needed: `npm ci` brings a matching ffmpeg (`ffmpeg-static`) |
| Discord bot | – | application, intents, invite – see [first setup](First-Setup-EN) |

> **Database:** **SQLite** only. Grumpy creates the file itself.

`npm ci` needs internet access: npm packages as well as the ffmpeg and Opus binaries come from npm and GitHub.

## Step by step

Example paths: program in `/opt/grumpycore`, service user `grumpy`. Other paths work the same – then adjust the systemd unit as well.

**1. Create a dedicated user**

```bash
sudo useradd --system --create-home --home-dir /var/lib/grumpy --shell /usr/sbin/nologin grumpy
```

**2. Get the code**

```bash
sudo git clone <repo-url> /opt/grumpycore
sudo chown -R grumpy:grumpy /opt/grumpycore
```

All further steps run **as `grumpy`**, not as root:

```bash
sudo -u grumpy -H bash
cd /opt/grumpycore
```

**3. Install and build**

```bash
npm ci                 # dependencies, Prisma client, ffmpeg, Opus
npm run build          # TypeScript + dashboard UI
```

The build reads the commit for the version display straight from Git. If you copied the code **without** `.git`, run `echo <commit> > BUILD_COMMIT` first (see [update & deploy](Update-and-Deploy-EN)).

**4. Folders, `.env` and config**

```bash
mkdir -p configs data logs cache
cp .env.example .env
chmod 600 .env
cp configs/config.example.yml configs/config.yml
```

In `.env`, put the database into the `data/` folder and add token/server:

```ini
DATABASE_PROVIDER=sqlite
DATABASE_URL="file:./data/grumpy.db"
DISCORD_TOKEN=your-bot-token
GUILD_ID=123456789012345678
```

You can put token and `guildId` into `configs/config.yml` instead – the env variables take precedence. Or leave both empty: the bot then opens the [setup wizard](Setup-Wizard-EN) at `http://<server>:3100/setup` on start (code in `journalctl -u grumpy`). Everything else: [first setup](First-Setup-EN) and [configuration](Configuration-EN).

> **Why `data/`?** The systemd unit only allows writes to `configs/`, `data/`, `logs/` and `cache/`. A database directly in the program folder would not be writable for the service.

**5. Create the database schema**

```bash
npm run db:push
```

Expected: `SQLite database grumpy.db created at file:./data/grumpy.db` and `Your database is now in sync with your Prisma schema`. `db:push` reads the same `.env` as the bot.

**6. Test run in the terminal**

```bash
npm start
```

Expected: start banner `GrumpyCore v…`, `[database] Connected (sqlite)`, the module YAMLs under `configs/modules/` and finally `Grumpy Bot is ready.` Stop with `stop` or Ctrl+C. Then `exit` (back to your own user).

> With a wrong token Grumpy stops with `TokenInvalid: An invalid token was provided.` – check the token.

## Permanent operation with systemd

**1. Install the unit**

```bash
sudo cp /opt/grumpycore/deploy/grumpy.service /etc/systemd/system/grumpy.service
command -v node        # check the path – the unit uses /usr/bin/node
sudo systemd-analyze verify /etc/systemd/system/grumpy.service
sudo systemctl daemon-reload
sudo systemctl enable --now grumpy
journalctl -u grumpy -f
```

**2. What the unit does**

| Setting | Value | Effect |
|---|---|---|
| `User` / `Group` | `grumpy` | does not run as root |
| `WorkingDirectory` | `/opt/grumpycore` | relative paths (`configs/`, `data/`, `logs/`) |
| `EnvironmentFile` | `/opt/grumpycore/.env` | database, token, dashboard secrets |
| `ExecStartPre` | `node scripts/db-push.js` | apply the database schema before every start |
| `ExecStart` | `node build/index.js` | the bot |
| `Restart` | `on-failure`, 10 s pause | restart after a crash or gateway watchdog exit; systemd gives up after 5 failed starts in 10 min |
| `KillMode` / `TimeoutStopSec` | `mixed` / `20` | SIGTERM to Node, Grumpy shuts down within 10 s |
| `ProtectSystem` | `strict` | everything read-only except `ReadWritePaths` |
| `ReadWritePaths` | `configs data logs cache` | the only places the bot may write (folders must exist) |
| more | `NoNewPrivileges`, `ProtectHome`, `PrivateTmp`, `PrivateDevices`, no capabilities … | `systemd-analyze security grumpy` ≈ 2.9 "OK" |

`ExecStartPre` deliberately calls `node scripts/db-push.js` instead of `npm run db:push`: the npm script also regenerates the Prisma client and writes into the program folder – that belongs to the update (`npm run build`), not to the start.

> Exit code 0 (e.g. after `systemctl stop`, or on the first start with `SETUP_WIZARD=false`) does **not** trigger a restart.

### Alternative: pm2

No systemd hardening, but quick to set up:

```bash
sudo npm install -g pm2
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && pm2 start build/index.js --name grumpy --kill-timeout 15000 && pm2 save'
sudo env PATH=$PATH pm2 startup systemd -u grumpy --hp /var/lib/grumpy
```

pm2 does not apply the database schema itself: after every update run `npm run db:push`, then `pm2 restart grumpy`. The bot reads `.env` on its own.

## Dashboard behind a reverse proxy

**1. `config.yml`**

```yaml
dashboard:
  enabled: true
  port: 3100
  host: "127.0.0.1"                     # listen locally only, the proxy sits in front
  publicUrl: "https://dash.example.org"
  trustProxy: ["127.0.0.1", "::1"]      # proxy on the same server
```

Client ID and secret are best kept in `.env` (`DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`).

**2. OAuth redirect** – in the Discord Developer Portal under *OAuth2 → Redirects* add exactly `https://dash.example.org/auth/callback`.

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

**4. Check:** `curl -s http://127.0.0.1:3100/api/health` → `{"ok":true,"ready":true}`. The dashboard starts only after a successful Discord login. Details: [dashboard](Dashboard-EN).

## Radio & ffmpeg

The [radio](GrumpyMusic-EN) uses the bundled ffmpeg from `node_modules/ffmpeg-static` and Opus from `@discordjs/opus`. You don't need a system ffmpeg; to use a different one anyway, put `FFMPEG_PATH=/usr/bin/ffmpeg` into `.env`.

## Updates

```bash
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && cp data/grumpy.db data/grumpy.db.bak'
sudo -u grumpy -H bash -c 'cd /opt/grumpycore && git pull && npm ci && npm run build'
sudo systemctl restart grumpy
journalctl -u grumpy -f          # wait for "Grumpy Bot is ready."
```

- **Restart right after the build.** `npm run build` replaces `build/`; until the restart the dashboard shows a white page.
- `ExecStartPre` applies the schema on restart.
- You don't need to touch `config.yml` – [auto-heal](Configuration-EN#auto-heal) adds new fields.
- Commit for the version display: comes from Git; without `.git` write `BUILD_COMMIT` first.

## Backups

```bash
sudo systemctl stop grumpy
sudo tar czf /var/backups/grumpy-$(date +%F).tar.gz -C /opt/grumpycore data configs .env
sudo chmod 600 /var/backups/grumpy-$(date +%F).tar.gz
sudo systemctl start grumpy
```

Restore: stop the service, extract the archive into `/opt/grumpycore`, `chown -R grumpy:grumpy` the folders, start the service (the schema is applied on start). More: [backups & logs](Backups-and-Logs-EN).

## Logs

| What | Command |
|---|---|
| Live console | `journalctl -u grumpy -f` |
| Since boot | `journalctl -u grumpy -b` |
| File logs | `/opt/grumpycore/logs/latest.log` + packed older runs |
| Service status | `systemctl status grumpy` |

## Troubleshooting

| Message / symptom | Cause | Fix |
|---|---|---|
| `status=226/NAMESPACE` on start | a folder from `ReadWritePaths` is missing | `mkdir -p configs data logs cache` in the program folder |
| `EROFS: read-only file system` | the bot wants to write outside `configs/ data/ logs/ cache/` (e.g. `DATABASE_URL` or `logging.dir` elsewhere) | move the path into `data/` or `logs/`, or extend `ReadWritePaths` |
| `status=203/EXEC` | Node is not at `/usr/bin/node` | `command -v node` and adjust `ExecStart`/`ExecStartPre`. Node from nvm under `/home` is blocked by `ProtectHome=true` – install Node system-wide |
| `TokenInvalid: An invalid token was provided` | wrong token | fix `.env`/`config.yml` |
| `Start request repeated too quickly` | 5 failed starts in 10 min | fix the cause, then `sudo systemctl reset-failed grumpy && sudo systemctl start grumpy` |
| Bot and `db:push` use different databases | older version: `db:push` did not read `.env` | use a current version or set `DATABASE_URL` as a real environment variable |
| `npm ci`: `Failed to download ffmpeg … statusCode: 500` | GitHub briefly didn't deliver the file | repeat `npm ci` |
| `npm ci`: error building `@discordjs/opus` | no prebuilt package for your Node version | install `build-essential` and `python3`, repeat `npm ci` |
| Cards without text | no font installed | `sudo apt install fonts-dejavu-core`, restart |
| `EACCES` during `npm ci` / build | built as root, files don't belong to `grumpy` | `sudo chown -R grumpy:grumpy /opt/grumpycore`, repeat as `grumpy` |
| Dashboard page stays white | not restarted after the build | `sudo systemctl restart grumpy` |

General problems: [troubleshooting](Troubleshooting-EN).

## See also

- [Installation](Installation-EN) – all options compared
- [First setup](First-Setup-EN)
- [Configuration](Configuration-EN)
- [Update & deploy](Update-and-Deploy-EN)
- [Backups & logs](Backups-and-Logs-EN)
- [Troubleshooting](Troubleshooting-EN)
