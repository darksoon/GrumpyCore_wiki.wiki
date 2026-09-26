# Troubleshooting

> 🇩🇪 [Deutsche Version](Troubleshooting)

Common problems from real-world operation – with cause and fix. Module-specific problems are also listed on each module page under "Troubleshooting".

**First look for any problem:** the console or `logs/latest.log`, then `/botstatus`.

## Startup & connection

**The bot exits immediately on the very first start.**
Intended. Without `configs/config.yml` Grumpy writes a template and exits with code 0 (so Pelican/Docker don't restart endlessly). Fill in token, `guildId` and IDs, then restart. → [First setup](First-Setup-EN)

**`[config] ❌ Invalid configs/config.yml` at startup.**
The message names the path and the problem, e.g. `token: Bot token required` or `guildId must be a Discord snowflake`. Common causes: missing quotes, tabs instead of spaces, a section written as a list instead of a key/value block. Auto-heal adds missing entries by itself – broken structures it does not fix.

**`DATABASE_PROVIDER="…" is not supported by this build`.**
This version only runs with SQLite. Set `DATABASE_PROVIDER=sqlite`.

**The bot doesn't come online / exits on its own after a while.**
Grumpy watches its Discord connection. discord.js reconnects by itself after disruptions. But if the bot is **not ready again for 5 minutes**, or network errors pile up (more than 10 in 10 minutes), Grumpy exits deliberately with code 1 and reports it to the error webhook. Your supervisor (Pelican, Docker `--restart`, systemd, pm2) then starts it fresh. **Without a supervisor it stays down** – see [installation](Installation-EN).

**Immediate exit with close code 4004, 4010–4014.**
Reconnecting cannot fix these codes:

| Code | Cause | Fix |
|---|---|---|
| 4004 | invalid token | regenerate the token in the Developer Portal and fill it in |
| 4013 | invalid intents | check the Grumpy version |
| 4014 | privileged intent not allowed | enable **Server Members** and **Message Content Intent** in the Developer Portal |
| 4010–4012 | sharding/API version | check the Grumpy version, update if needed |

**Setup status shows "Configured guild … not found".**
The bot is not on the server from `guildId` – invite it with the invite link ([first setup](First-Setup-EN)).

## Commands & modules

**Slash commands are missing.**
- The module is turned off under `addons` – or it was just turned on and the bot hasn't been restarted yet.
- Commands are registered **only on the server from `guildId`**. Other servers have no slash commands.
- Many commands are by default only visible to members with certain permissions (e.g. "Manage Server"). Under *Server Settings → Integrations → Grumpy* this may have been adjusted per role/channel. → [Permission model](Permissions-EN)
- Reload the Discord client (Ctrl+R) if the command cache is stuck.

**Module toggle flipped, but nothing happens.**
Module toggles (`addons.*`) take effect only **after a restart** – whether via the file, `/settings addon` or the dashboard. Channel and role IDs as well as module settings apply immediately.

**My change in a module YAML has no effect.**
After editing the file, run the module's `reload` command (e.g. `/mod reload`) or restart. If Grumpy reports invalid values, **only the affected field** falls back to its default; if the file is unreadable, your version is kept next to it as `<module>.broken.yml`. → [Configuration](Configuration-EN)

**Bot doesn't assign a role / "Missing Permissions".**
The bot role must be above the role to assign and have "Manage Roles". In some places Grumpy deliberately refuses to hand out roles with dangerous permissions. → [Protection features](Security-EN)

## Dashboard

**The dashboard doesn't start.**
The console shows `[dashboard] enabled but not started: …` with the reason – usually `clientId`/`clientSecret` are missing (or the env variables `DASHBOARD_CLIENT_ID`/`DASHBOARD_CLIENT_SECRET`). With `could not listen on …` the port is in use or not exposed.

**Login fails ("invalid redirect_uri").**
In the Discord Developer Portal under *OAuth2 → Redirects* there must be exactly `<publicUrl>/auth/callback`, and `dashboard.publicUrl` must match the address you open the dashboard with.

**After logging in I don't see my server / 403.**
You need owner, Administrator or "Manage Server" permissions on the server, or a role that was granted areas under **Dashboard access** (dashboard access). Grumpy itself must also be on the server, and if `dashboard.allowedGuildIds` is set, the server must be listed there. Permissions are checked fresh on every request. → [Dashboard](Dashboard-EN)

**Login message "You are not on any server where Grumpy is running …".**
Since 2.1.1 only people who share at least one (allowed) server with Grumpy get a session. Join the server or check `dashboard.allowedGuildIds`. → [Configuration](Configuration-EN)

**I get logged out unexpectedly.**
A session ends after 7 days or after **3 days without use**. Each person has at most **5** concurrent sessions – logging in on a sixth device drops the one unused for the longest time. "Sign out everywhere" (log out everywhere) ends all of them at once. → [Protection features](Security-EN)

**Settings cannot be saved or are greyed out.**
Module settings, module toggles and central channels/roles are global and can only be changed in the main server (`guildId`). A module's settings belong to that module's area (e.g. Tickets → area "Tickets"); Moderation, Welcome and Minecraft may only be changed by administrators. → [Settings in the dashboard](Dashboard-Settings-EN)

**Saving reports "Rolle nicht vergebbar (…)" or "Rolle nicht pingbar (…)".**
You entered a role that Grumpy later grants automatically (e.g. a reward, birthday, team or verification role) or pings. You may only enter such roles if you could grant or ping them yourself: below your highest role, without staff permissions (unless you are an administrator), non-mentionable roles only with "Mention @everyone". → [Permission model](Permissions-EN)

**Dashboard page stays white after an update.**
The UI was updated but the bot was not restarted. The web server only learns the new asset file names at a restart and serves the HTML page instead of JavaScript/CSS. **Fix:** restart the bot and check the asset URLs from `index.html` one by one (content type and size, not just status 200). → [Update & deploy](Update-and-Deploy-EN)

**Bottom left only shows the version, no commit.**
There was no `.git` and no `BUILD_COMMIT` file where you built. Write `git rev-parse --short HEAD > BUILD_COMMIT` before the build and rebuild. → [Update & deploy](Update-and-Deploy-EN)

**Saving in the dashboard fails sporadically, or your IP gets banned.**
A web application firewall or IPS in front of the reverse proxy (e.g. broad OWASP rule sets) may consider the dashboard's JSON requests attacks and block them or ban the admin IP. Check the firewall logs and exclude the dashboard domain specifically from overly broad rules – without blanket IP exceptions.

**Reverse proxy no longer starts after a config change.**
Some proxies (e.g. Caddy) refuse to start if they may not create a newly configured log file – which takes down every site behind the proxy. Create the log file beforehand and hand it to the proxy user, and validate the config before reloading.

**Rate limit / "Too many requests".**
Login and API are rate-limited. Wait a moment. Behind a proxy, `dashboard.trustProxy` must include the proxy so the real client IP counts.

## Modules with external services

**Minecraft only shows "online"/"offline", never "starting" or "shutting down".**
Without a Pelican key Grumpy only knows the server list ping. Intermediate states need a **client API key** of the panel (starts with `pacc_`) in `PELICAN_API_KEY` or `pelican.apiKey`. An application key (`papp_…`) provides no live state. If the panel sits behind a CDN/proxy, an IP restriction on the key doesn't work because the panel sees the proxy IP. → [Minecraft](GrumpyMinecraft-EN)

**Minecraft start/stop is announced twice.**
Besides Grumpy another status service (script, plugin, second bot) posts into the same channel. After `/mc setup ankuendigungen` turn the other service off.

**Twitch commands answer "not configured".**
`twitchClientId` and `twitchClientSecret` are missing in `config.yml`. Twitch allows no access without an app – create one for free at dev.twitch.tv. The setup status then shows `twitch: 🟡 enabled (no credentials — inactive)`. → [Twitch](GrumpyTwitch-EN)

**Radio stays silent.**
Grumpy ships its own ffmpeg. If you set `FFMPEG_PATH`, the path must be correct. The bot also needs "Connect" and "Speak" in the voice channel. → [Radio](GrumpyMusic-EN)

## Getting help

If none of this fits: check `logs/latest.log` (possibly with `NODE_ENV=development`) and the error webhook messages. Details on logs: [backups & logs](Backups-and-Logs-EN).

## See also

- [Update & deploy](Update-and-Deploy-EN)
- [Configuration](Configuration-EN)
- [Permission model](Permissions-EN)
