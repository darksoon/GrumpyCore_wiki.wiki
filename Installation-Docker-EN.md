# Installation with Docker

> 🇩🇪 [Deutsche Version](Installation-Docker)

Grumpy ships its own `Dockerfile` and an example `docker-compose.yml`. With them the bot runs in a container without a Pelican panel – with fixed volumes for settings, database and logs, and automatic restarts.

The commands on this page were tested exactly as shown. Overview of all options: [Installation](Installation-EN).

## Requirements

| What | Details |
|---|---|
| Docker | Docker Engine with **Compose v2** (`docker compose version`) |
| Disk | about **800 MB** for the final image, plus about 1.5 GB for the build stage while building |
| RAM | about 512 MB for one server; a bit more with dashboard, radio and image cards |
| Internet while building | `npm ci` downloads packages and the ffmpeg and Opus binaries from GitHub |
| Discord bot | application with token, intents and invite – see [first setup](First-Setup-EN) |

> **Database:** Grumpy runs on **SQLite** only. The file lives in the `/app/data` volume.

## What's in the image

| Item | Value |
|---|---|
| Base | build: `node:24-trixie` · runtime: `node:24-trixie-slim` (Node 22 via `--build-arg NODE_VERSION=22`) |
| User | `node` (UID 1000) – **not** root |
| Working directory | `/app` |
| Volumes | `/app/configs` (settings), `/app/data` (database), `/app/logs` (file logs) |
| Database | `DATABASE_URL=file:/app/data/grumpy.db` |
| Port | `3100` – only for the [dashboard](Dashboard-EN) |
| Start | check write permissions → apply database schema (`db push`) → `node build/index.js` |
| Stop | `docker stop` sends SIGTERM straight to Node → graceful shutdown (max. 10 s) |
| Healthcheck | dashboard on: `GET /api/health` must report `ok` and `ready` · dashboard off: process check |
| Extras | a font for rank, level and welcome cards; ffmpeg for the radio is included |

## Step by step

**1. Get the code**

```bash
git clone <repo-url> grumpycore
cd grumpycore
```

**2. Create `.env`**

```bash
cp .env.example .env
```

Fill in at least this (the rest may stay empty):

```ini
DISCORD_TOKEN=your-bot-token
GUILD_ID=123456789012345678
```

`DATABASE_PROVIDER` and `DATABASE_URL` from `.env` don't matter in the container – `docker-compose.yml` pins them to the path inside the volume.

**3. Build and start**

```bash
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
docker compose logs -f
```

`BUILD_COMMIT` makes the dashboard show version **and** commit in the bottom left – there is no `.git` inside the container.

**4. What happens on first start**

| Start | Log | Meaning |
|---|---|---|
| 1st | `SQLite database grumpy.db created at file:/app/data/grumpy.db` | database created in the volume |
| 1st | box `Grumpy — first-time setup` with `Setup code: …` | only without token/server ID: the [setup wizard](Setup-Wizard-EN) waits at `http://localhost:3100/setup` |
| 1st | `[config] auto-healed configs/config.yml — …` | missing toggles added ([auto-heal](Configuration-EN#auto-heal)) |
| 1st | `[database] Connected (sqlite)` · `Grumpy Bot is ready.` | bot is online |

With `DISCORD_TOKEN` and `GUILD_ID` in `.env` the bot starts right away. Without them, open the wizard – on a remote server through an SSH tunnel: `ssh -L 3100:127.0.0.1:3100 user@server`, then `http://localhost:3100/setup`. After saving the bot carries on without a restart.

**5. Adjust settings** – continue with the [first setup](First-Setup-EN) (channels, roles) and the [configuration](Configuration-EN). Most of it is easiest in the [dashboard](Dashboard-EN). Editing the file directly:

```bash
docker compose cp grumpy:/app/configs/config.yml ./config.yml
# edit config.yml …
docker compose cp ./config.yml grumpy:/app/configs/config.yml
docker compose run --rm --no-deps --user root --entrypoint chown grumpy -R node:node /app/configs
docker compose restart grumpy
```

> **Important:** `docker compose cp` creates the file as `root`. Without the `chown`, Grumpy can no longer change the file itself (auto-heal, `/settings`, dashboard).

## Volumes and file permissions

The default is **named volumes** (`grumpy-configs`, `grumpy-data`, `grumpy-logs`). Docker takes the permissions from the image – this works out of the box, even with `userns-remap`.

Prefer **host folders** (bind mounts)? Swap the three lines in `docker-compose.yml` and hand the folders to the container user first:

```bash
mkdir -p configs data logs
sudo chown -R 1000:1000 configs data logs
```

| Docker daemon | UID on the host |
|---|---|
| default | `1000` |
| with `userns-remap` | base from `/etc/subuid` (line `dockremap`) + 1000, usually **`101000`** |

If the permissions are wrong, the container stops right away with a clear message:

```text
[entrypoint] ❌ /app/configs is not writable for UID 1000.
```

## Configuration & environment variables

| Variable | Where | Meaning |
|---|---|---|
| `DISCORD_TOKEN` | `.env` | overrides `token` from `config.yml` |
| `GUILD_ID` | `.env` | overrides `guildId` |
| `DASHBOARD_CLIENT_ID` / `DASHBOARD_CLIENT_SECRET` / `DASHBOARD_SESSION_SECRET` | `.env` | dashboard secrets, take precedence over `config.yml` |
| `DATABASE_URL` | `docker-compose.yml` | fixed `file:/app/data/grumpy.db` |
| `CONFIG_DIR` | `docker-compose.yml` | fixed `/app/configs` |
| `BUILD_COMMIT` | shell while building | commit for the version display |
| `SKIP_DB_PUSH=1` | optional | do **not** apply the schema on start (troubleshooting only) |

Everything else lives in `config.yml` – see [configuration](Configuration-EN).

## Dashboard behind a reverse proxy

In the compose example the port is bound to **`127.0.0.1` only**: `127.0.0.1:3100:3100`. The dashboard becomes reachable from outside only through a reverse proxy with TLS.

**1. `config.yml`**

```yaml
dashboard:
  enabled: true
  port: 3100
  host: "0.0.0.0"                       # required in the container, otherwise Docker can't reach it
  publicUrl: "https://dash.example.org"
  trustProxy: ["172.20.0.1"]            # example – gateway of your compose network, see below
```

Client ID and secret are best set via `.env` (`DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET`, `DASHBOARD_SESSION_SECRET`).

**2. OAuth redirect** – in the Discord Developer Portal under *OAuth2 → Redirects* add exactly `https://dash.example.org/auth/callback` (`<publicUrl>/auth/callback`).

**3. Set `trustProxy` correctly.** A proxy on the host reaches the container through the **gateway of the Docker network** – that is the address Grumpy sees as the sender. Find it with:

```bash
docker network inspect grumpycore_default -f '{{(index .IPAM.Config 0).Gateway}}'
```

(`grumpycore` = name of your project folder.) Exactly this address belongs in `trustProxy`. If it's wrong, Grumpy only sees the gateway instead of the real visitor IP in logs and rate limits.

**4. Proxy**

Caddy (handles TLS and `X-Forwarded-For` automatically):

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

**5. Check**

```bash
curl -s https://dash.example.org/api/health    # {"ok":true,"ready":true}
docker compose ps                               # STATUS … (healthy)
```

> The dashboard starts **only after a successful Discord login**. With a wrong token `/api/health` is not reachable and the container stays `unhealthy`.

## Radio & ffmpeg

The [radio](GrumpyMusic-EN) needs ffmpeg and Opus. Both are in the image (`ffmpeg-static`, `@discordjs/opus`); you don't need a system ffmpeg. To use a different ffmpeg anyway, set `FFMPEG_PATH` to its path.

## Updates

```bash
cd grumpycore
git pull
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
docker compose logs -f          # wait for "Grumpy Bot is ready."
```

- The database schema is applied automatically on every start.
- You don't need to touch `config.yml` – [auto-heal](Configuration-EN#auto-heal) adds new fields.
- `up -d --build` always replaces the container with a new one. That also takes care of the restart required after a dashboard-only update (see [update & deploy](Update-and-Deploy-EN)).
- Clean up old images: `docker image prune`.

## Backups

Stop first, then copy out database and settings:

```bash
B=./backup-$(date +%F) && mkdir -p "$B"
docker compose stop grumpy
docker compose cp grumpy:/app/data    "$B/data"
docker compose cp grumpy:/app/configs "$B/configs"
docker compose start grumpy
chmod -R go-rwx "$B"                    # contains token and secrets
```

Restore: stop the container, copy the files back with `docker compose cp`, run the `chown` from step 5, start. More: [backups & logs](Backups-and-Logs-EN).

## Logs

| What | Command |
|---|---|
| Live console | `docker compose logs -f` |
| Last 200 lines | `docker compose logs --tail 200` |
| File logs | in the `grumpy-logs` volume: `latest.log` + packed older runs |
| Health status | `docker inspect grumpycore --format '{{json .State.Health}}'` |

Console input (`stop`, `help`) is off in the container – stop it with `docker compose stop`.

## Troubleshooting

| Message / symptom | Cause | Fix |
|---|---|---|
| `[entrypoint] ❌ /app/… is not writable for UID 1000` | bind mount owned by root | `chown -R 1000:1000`, or `101000:101000` with `userns-remap` (see above) |
| Container keeps restarting, log: `TokenInvalid: An invalid token was provided` | wrong token | fix `.env`/`config.yml`, `docker compose up -d`. Docker waits longer between attempts each time (up to 1 min). |
| Container runs but the bot never comes online, log shows `Setup code` | token/server ID missing, the [setup wizard](Setup-Wizard-EN) is waiting | open the wizard (SSH tunnel) or fill in `.env` and `docker compose up -d` |
| `[schema-engine] error: Error: kill EACCES` on start | Prisma tries to end its helper process, AppArmor forbids that inside the container | harmless, `in sync` follows right after |
| `unhealthy` although the bot runs | dashboard enabled but not started (login failed or `[dashboard] enabled but not started`) | check the log, set client ID/secret |
| `npm ci` fails during build: `Failed to download ffmpeg … statusCode: 500` | GitHub briefly didn't deliver the binary | just repeat the build |
| Grumpy can't save `config.yml` | file created as root via `docker compose cp` | the `chown` command from step 5 |
| Dashboard page stays white | old container with new assets | `docker compose up -d --build` (new container) |
| Visitor IP in the log is always `172.x.0.1` | `trustProxy` doesn't match the gateway | look up the gateway and set it (see above) |

General problems: [troubleshooting](Troubleshooting-EN).

## Without Compose

```bash
docker build --build-arg BUILD_COMMIT=$(git rev-parse --short HEAD) -t grumpycore .
docker run -d --name grumpycore --restart unless-stopped \
  --env-file .env \
  -e DATABASE_PROVIDER=sqlite -e DATABASE_URL=file:/app/data/grumpy.db \
  -v grumpy-configs:/app/configs -v grumpy-data:/app/data -v grumpy-logs:/app/logs \
  -p 127.0.0.1:3100:3100 --stop-timeout 20 \
  grumpycore
```

> The two `-e` matter: `docker run --env-file` keeps quotes literally and would otherwise point `DATABASE_URL="file:./grumpy.db"` from `.env` into the read-only program folder. `-e` wins over `--env-file`.

## See also

- [Installation](Installation-EN) – all options compared
- [First setup](First-Setup-EN)
- [Configuration](Configuration-EN)
- [Update & deploy](Update-and-Deploy-EN)
- [Backups & logs](Backups-and-Logs-EN)
- [Troubleshooting](Troubleshooting-EN)
