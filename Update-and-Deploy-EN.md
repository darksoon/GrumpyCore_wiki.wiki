# Update & deploy

> 🇩🇪 [Deutsche Version](Update-and-Deploy)

How to put a new Grumpy version into operation safely. The steps apply to every installation method; Pelican specifics follow below.

## Short version

1. **Back up:** copy the database and `configs/` ([backups & logs](Backups-and-Logs-EN)).
2. **Get the code:** `git pull` or upload new files.
3. **Dependencies:** `npm ci`
4. **Optional check:** `npm test`
5. **Record the commit** (only if there is no `.git` where you build): `git rev-parse --short HEAD > BUILD_COMMIT`
6. **Build:** `npm run build`
7. **Database schema:** `npm run db:push`
8. **Restart** – always, even if "only" the dashboard UI changed.
9. **Verify:** console, `/botstatus`, dashboard (see below).

You don't have to touch `config.yml` or the module YAMLs after an update: [auto-heal](Configuration-EN#auto-heal) adds new toggles and fields at startup.

## Why always restart?

- **Modules and commands** are only loaded at startup.
- **Dashboard UI:** the built-in web server records the file names under `assets/` at startup. Every UI build produces new (hashed) file names. Without a restart the server answers requests for the new `.js`/`.css` files with the HTML start page – the browser rejects them and **the page stays white**.

## Version display and `BUILD_COMMIT`

The dashboard shows the version (from `package.json`) and the commit in the bottom left. The UI build reads the commit from Git. If you build somewhere **without `.git`** (e.g. inside the Pelican volume), write it to the file `BUILD_COMMIT` first:

```bash
git rev-parse --short HEAD > BUILD_COMMIT   # run in the Git checkout, copy the file along
```

If both are missing, the dashboard only shows the version. For the build to read the version, `package.json`, `package-lock.json` and the `dashboard-ui/` folder (without `node_modules`) must be present where you build.

## Pelican: typical flow

1. Build and test in the Git checkout: `npm ci`, `npm test`, `npm run build`.
2. Back up the database file.
3. Create `BUILD_COMMIT` (see above).
4. Transfer the files into the server volume (SFTP, `rsync` …). Do **not** copy or delete: `node_modules`, `.git`, `configs/`, `logs/`, the database file(s) and `.env`. Then set the file owner to the container user.
5. **Restart** the server in the panel. The startup command automatically runs:
   - `npm ci --omit=dev` if `package-lock.json` is newer than `node_modules`,
   - `npm run db:push` (apply schema, generate Prisma client),
   - `node build/index.js`.
6. Wait until the console shows `Grumpy Bot is ready.`

> If you build inside the volume (source instead of a finished `build/`), `BUILD_COMMIT` must be in the volume before the build.

## Verify after deploying

| Check | Expected |
|---|---|
| Console | `Grumpy Bot is ready.` and the setup status table without unexpected ❌ |
| Start banner in the console | `GrumpyCore v<new version>` |
| `/botstatus` | all desired modules active |
| `GET <publicUrl>/api/health` | `{"ok":true,"ready":true}` |
| Dashboard assets | load `index.html`, fetch the `assets/*.js` and `*.css` it references one by one: content type must be `application/javascript` or `text/css`, size plausible – **don't just look at HTTP 200** |
| Dashboard in the browser | login page appears, version + commit in the bottom left |

## Versioning

Grumpy uses [SemVer](https://semver.org/):

| Part | When |
|---|---|
| Patch (`2.1.x`) | bug fixes |
| Minor (`2.x.0`) | new features |
| Major (`x.0.0`) | changes that break existing configs or workflows |

The version lives in `package.json`, every change goes into `CHANGELOG.md`. See [changelog](Changelog-EN).

## Shutting down

Grumpy shuts down cleanly on **SIGTERM** (Pelican "Stop", `docker stop`, `systemctl stop`) and **SIGINT** (Ctrl+C): background jobs stop, the radio disconnects, the dashboard closes, the database disconnects. If this takes longer than **10 seconds**, the process is killed hard. A second signal exits immediately.

In a console with a TTY (e.g. Pelican) the inputs `stop`, `exit` or `quit` work too; `help` or `?` lists them.

## See also

- [Installation](Installation-EN)
- [Backups & logs](Backups-and-Logs-EN)
- [Troubleshooting](Troubleshooting-EN)
- [Changelog](Changelog-EN)
