# Installation

> 🇩🇪 [Deutsche Version](Installation)

Grumpy is a plain Node.js process. You can run it through a **Pelican panel** (that is how the production instance runs), in your own **Docker** container, or **natively** with Node. This page compares them and covers the Pelican panel in detail.

Afterwards continue with the **[setup wizard](Setup-Wizard-EN)** in your browser – token, intents, server and dashboard without editing the config – or the classic way with the [first setup](First-Setup-EN) via file.

## Which option fits?

| | Pelican panel | Docker | Native (systemd) |
|---|---|---|---|
| Guide | [below](#option-a--pelican-panel-wings) | [Installation with Docker](Installation-Docker-EN) | [Installation without containers](Installation-Native-EN) |
| You need | Pelican panel + Wings | Docker Engine + Compose v2 | Node.js 22+, git |
| Restart after a crash | Wings | `restart: unless-stopped` | `Restart=on-failure` |
| Database schema on start | startup command (`npm run db:push`) | entrypoint | `ExecStartPre` |
| Console (`stop`, `help`) | yes | no – `docker compose stop` | no – `systemctl stop` |
| Isolation | container | container, not running as root | own user, file system read-only except data folders |
| Update | upload files, restart | `git pull` + `docker compose up -d --build` | `git pull`, `npm ci`, `npm run build`, restart |
| Good for | existing panel, web console, SFTP | simple servers without a panel | full control, no Docker |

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
| `DISCORD_TOKEN` | – (optional) | Bot token. Overrides `token` from `config.yml`. Leave empty → [setup wizard](Setup-Wizard-EN). |
| `GUILD_ID` | – (optional) | ID of your main server. Overrides `guildId`. Leave empty → choose the server in the wizard. |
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

**4. Start the server.** If token or server ID is missing, the console shows address and code of the [setup wizard](Setup-Wizard-EN): `http://<allocation IP>:<port>/setup`. Otherwise Grumpy creates all module YAMLs under `configs/modules/` and prints a setup status table. Continue with the [first setup](First-Setup-EN).

> The installer's `config.yml` still contains `ownerIds: []`. The key is no longer used and is removed automatically at startup (auto-heal, see [configuration](Configuration-EN#auto-heal)).

## Option B – Docker

The repository contains a `Dockerfile`, `docker-compose.yml` and an entrypoint: multi-stage build with Node 24, the bot runs as user `node`, volumes for `configs/`, database and `logs/`, healthcheck via `/api/health`.

```bash
cp .env.example .env                  # fill in DISCORD_TOKEN and GUILD_ID
export BUILD_COMMIT=$(git rev-parse --short HEAD)
docker compose up -d --build
```

Step by step with file permissions, reverse proxy, updates and troubleshooting: **[Installation with Docker](Installation-Docker-EN)**.

> On the first start without token/server ID Grumpy opens the [setup wizard](Setup-Wizard-EN): with the example compose at `http://localhost:3100/setup`, from your PC through an SSH tunnel. The code is in `docker compose logs`. With token and server from `.env` it starts right away.

## Option C – Native (systemd, pm2 …)

```bash
npm ci && npm run build
mkdir -p configs data logs cache
cp .env.example .env                  # DATABASE_URL="file:./data/grumpy.db"
npm run db:push
npm start                             # test run
```

For permanent operation the repository ships `deploy/grumpy.service` (own user, schema before every start, crash restart, `ProtectSystem=strict`). Step by step including the pm2 alternative: **[Installation without containers](Installation-Native-EN)**.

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

- [Installation with Docker](Installation-Docker-EN)
- [Installation without containers](Installation-Native-EN)
- [First setup](First-Setup-EN)
- [Configuration](Configuration-EN)
- [Update & deploy](Update-and-Deploy-EN)
- [Backups & logs](Backups-and-Logs-EN)
