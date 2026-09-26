# Backups & logs

> 🇩🇪 [Deutsche Version](Backups-and-Logs)

## Backups

### What you should back up

| What | Where | Why |
|---|---|---|
| **Database** | SQLite file from `DATABASE_URL` (default `grumpy.db`, `database.sqlite` with the Pelican egg) | warnings, tickets, XP, feeds, triggers, custom commands, panels, dashboard sessions and log – everything not stored in YAML |
| **Configuration** | `configs/` (incl. `config.yml`, `modules/*.yml`, possibly `*.broken.yml`) | all settings |
| **`.env`** | working directory | only if you keep secrets there |
| Logs (optional) | `logs/` | for later error analysis |

You don't need to back up the code itself – it comes from the repository.

### How to back up properly

- Take a copy of the database **before every update** (see [update & deploy](Update-and-Deploy-EN)).
- Ideally copy the SQLite file with the **bot stopped**. While running, any `-wal`/`-shm` files belong to it, otherwise the copy may be incomplete.
- Backups contain tokens and secrets (`config.yml`, `.env`, `minecraft.yml`): set tight file permissions (e.g. `600`) and don't store them publicly.
- Restore: stop the bot, copy the file(s) back, run `npm run db:push` (brings the schema up to the code's state), start the bot.

### Server backup in the dashboard

Independently of this, the dashboard can back up a server's **Discord structure**: roles, categories, channels and channel permissions as JSON – for the main server additionally module toggles and channel/role assignments. The import shows a preview first and deletes nothing. Details: [server backup](Dashboard-Backup-EN).

This does **not** replace backing up the database.

## Logs

### Console

Everything Grumpy prints is visible in the Pelican console, with `journalctl -u <service>` or `docker logs`. With `NODE_ENV=development` it gets more verbose.

### File logs

With `logging.enabled: true` (default) Grumpy mirrors the console into files – Minecraft-server style:

```
logs/
├── latest.log             current run
├── 2026-09-26-1.log.gz    previous run from today
├── 2026-09-26-2.log.gz    second restart on the same day
└── 2026-09-25-1.log.gz
```

- At startup the old `latest.log` is compressed and named by date + running number.
- If `latest.log` grows beyond `logging.maxSizeMb` (default 50 MB) while running, it is rotated immediately.
- Archives older than `logging.retentionDays` (default 7) are deleted at startup and every 6 hours after that; `0` keeps everything.
- If the disk can't keep up, Grumpy skips lines only in the **file** and notes how many. The console stays complete.

All keys: [configuration](Configuration-EN).

### Error webhook

Put the URL of a Discord webhook under `errorWebhook` in `config.yml`. Grumpy then reports there:

- crashes and unhandled errors,
- connection problems with Discord after which it exits,
- invalid values in module YAMLs (which fields fell back to their defaults).

Identical messages are coalesced for 60 seconds so a recurring error doesn't flood the channel. If the webhook is broken or rate-limited, Grumpy silently ignores it.

### Logs in Discord

- **Mod log** (`channels.mod-log`): moderation actions, server audit (channels, roles, members, messages …) and every change made through the dashboard.
- **Ticket log** (`channels.ticket-log`): ticket history and transcripts.
- **Dashboard log:** see [audit log](Dashboard-Audit-Log-EN).

## See also

- [Update & deploy](Update-and-Deploy-EN)
- [Troubleshooting](Troubleshooting-EN)
