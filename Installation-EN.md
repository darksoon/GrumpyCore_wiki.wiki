# Installation

> 🇩🇪 [Deutsche Version](Installation)

Grumpy is a plain Node.js process. You can run it through a **Pelican panel** (that is how the production instance runs), in your own **Docker** container, or **natively** with Node. This page covers all three ways.

Afterwards continue with the [first setup](First-Setup-EN) (Discord app, intents, invite link) and the [configuration](Configuration-EN).

## Requirements

| What | Details |
|---|---|
| Node.js | **22 or newer** (`engines.node: ">=22.0.0"` in `package.json`). The Pelican egg uses `nodejs_24` or `nodejs_22`. |
| npm | ships with Node |
| Build tools | `build-essential` and `python3`, in case native packages (Opus, Canvas) have to be rebuilt |
| Discord bot | application in the Developer Portal with a token – see [first setup](First-Setup-EN) |
| Database | SQLite – the file is created automatically |
| RAM | about 512 MB is enough for one server; plan a bit more with dashboard, radio and image cards |

> **Database:** The Prisma schema knows `sqlite`, `mysql`/`mariadb` and `postgres`, but the current version **ships only the SQLite driver**. If you set `DATABASE_PROVIDER` to anything else, the bot stops at startup with a clear message. Use `DATABASE_PROVIDER=sqlite`.

## Option A – Pelican panel (Wings)

Recommended if you already run a Pelican panel: you get a console, file manager/SFTP, resource limits and automatic restarts after a crash.

**1. Import the egg.** The file `pelican-egg.json` is in the repository. Upload it in the panel under *Eggs → Import*.

| Egg property | Value |
|---|---|
| Docker images | `ghcr.io/parkervcp/yolks:nodejs_24` (default), `…:nodejs_22` |
| Installer container | `ghcr.io/parkervcp/installers:debian` |
| Startup command | `npm ci --omit=dev` (only if `node_modules` is missing or `package-lock.json` is newer) → `npm run db:push` → `node build/index.js` |
| "Started" detection | console line `Grumpy Bot is ready` |
| Stop | `^C` (SIGINT → graceful shutdown) |

**Egg variables:**

| Variable | Default | Meaning |
|---|---|---|
| `DISCORD_TOKEN` | – (required) | Bot token. Overrides `token` from `config.yml`. |
| `GUILD_ID` | – (required) | ID of your main server. Overrides `guildId`. |
| `LANGUAGE` | `en` | Only used for the first `config.yml` the installer writes (`de` or `en`). |
| `DATABASE_PROVIDER` | `sqlite` | Database backend (currently only `sqlite` works). |
| `DATABASE_URL` | `file:./database.sqlite` | Path or connection URL of the database. |
| `NODE_ENV` | `production` | `development` enables more verbose logs. |

**2. Upload the files – before installing.** The installer detects what you uploaded:

- a release archive `grumpy-bot-*.tar.gz` (extracted and deleted),
- a finished build (`build/index.js` present → production dependencies only),
- or the source code (`src/` + `package.json` → install all dependencies and build).

Without `package.json` the installer stops with a hint.

**3. Run the installation.** The installer also creates:

- `configs/config.yml` from the variables (only if none exists yet),
- a `.env` with `DATABASE_PROVIDER`, `DATABASE_URL`, `NODE_ENV`,
- the database schema (`npm run db:push`).

**4. Start the server.** On first start Grumpy creates all module YAMLs under `configs/modules/` and prints a setup status table. Continue with the [first setup](First-Setup-EN).

> The installer's `config.yml` still contains `ownerIds: []`. The key is no longer used and is removed automatically at startup (auto-heal, see [configuration](Configuration-EN#auto-heal)).

## Option B – Docker (without a panel)

There is no official Dockerfile in the repository. A plain Node image is enough:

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

Important:

- **Volumes** for `configs/`, the database and `logs/` are mandatory, otherwise settings and data are gone after the next `docker run`.
- `--restart unless-stopped` replaces Wings' crash restart. Grumpy deliberately exits on unrecoverable errors (see [troubleshooting](Troubleshooting-EN)).
- You only need port `3100` if you use the [dashboard](Dashboard-EN). Publish it locally only and put a TLS reverse proxy in front.
- On the very first start without `configs/config.yml`, Grumpy writes a template and exits with code 0. With `--restart unless-stopped` Docker does not restart it – fill in the values and start the container yourself.

## Option C – Native (systemd, pm2 …)

```bash
git clone <repo-url> grumpycore
cd grumpycore
npm ci                 # installs everything and generates the Prisma schema
npm run build          # build TypeScript + dashboard UI
npm run db:push        # create/update the database schema
npm start              # first start: writes configs/config.yml and exits
```

Then fill in `configs/config.yml` ([first setup](First-Setup-EN)) and run `npm start` again.

**For continuous operation** you need a supervisor that restarts the process after a deliberate exit.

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

## npm scripts

| Script | What it does |
|---|---|
| `npm run build` | Full rebuild: clear `build/`, generate Prisma client, compile TypeScript, copy YAML/JSON, build dashboard UI |
| `npm start` | Starts `build/index.js` |
| `npm run dev` | Development with hot reload (`tsx watch`) |
| `npm run dev:ui` | Vite dev server for the dashboard UI (proxy to the bot, port 3100) |
| `npm run build:ui` | Build only the dashboard UI |
| `npm run db:push` | Generate the schema from `prisma/schema.template.prisma` and apply it to the DB – after every update |
| `npm run db:generate` | Only generate the Prisma client |
| `npm run db:studio` | Open Prisma Studio (DB browser) |
| `npm test` | Test suite (Vitest) |

## Console

In the Pelican console or a real terminal (TTY) Grumpy understands:

| Input | Effect |
|---|---|
| `stop`, `exit`, `quit` | Graceful shutdown |
| `help`, `?` | List of console commands |

Without a TTY (systemd, pm2, Docker without `-it`) console input is off. Then stop with SIGTERM (`systemctl stop`, `docker stop`, `pm2 stop`).

## See also

- [First setup](First-Setup-EN)
- [Configuration](Configuration-EN)
- [Update & deploy](Update-and-Deploy-EN)
- [Backups & logs](Backups-and-Logs-EN)
