# Changelog

> 🇩🇪 [Deutsche Version](Changelog)

The complete change log lives in the repository: **[CHANGELOG.md](https://dev.sven-neurath.de/darksoon/GrumpyCore/src/branch/main/CHANGELOG.md)**. This is just the summary. The version you are running is shown in the console start banner (`GrumpyCore v…`) and in the dashboard's bottom left (version + commit).

## 2.4.0 — 2026-09-26

- **[Setup wizard](Setup-Wizard-EN):** without token/server ID the bot opens a setup page in the browser on start (code in the console) – token, intents, invite, server, language and dashboard without editing the config. The file stays as the second way; `SETUP_WIZARD=false` turns the wizard off.
- Pelican egg: `DISCORD_TOKEN` and `GUILD_ID` are optional.

## 2.3.0 — 2026-09-26

- **Installing without Pelican:** Docker (`Dockerfile`, `docker-compose.yml`) and native with systemd — see [Installation with Docker](Installation-Docker-EN) and [Installation without containers](Installation-Native-EN).
- `npm run db:push` now reads `.env` like the bot itself (previously the database ended up in the wrong place on native installs).
- Dashboard: page name in the header for members/roles, counter template shows `{count}`.

## 2.2.2 — 2026-09-26

- Dashboard: member profile failed to open (invalid banner size) — fixed.

## Versioning

Grumpy follows [SemVer](https://semver.org/):

- **Patch** (`2.1.1`) – bug fixes
- **Minor** (`2.2.0`) – new features
- **Major** (`3.0.0`) – changes that break existing configs or workflows

## 2.2.1 – 2026-09-26

- **Radio:** when switching stations Grumpy now checks the new station first (address, safety check, response, audio). If it is not reachable, the current station keeps playing and you get a clear message ("the stream address no longer exists" etc.). → [Radio](GrumpyMusic-EN)
- ClubTime.FM, CoreTime.FM and ReplayFM removed from the default stations – their stream addresses no longer exist or now belong to third parties. The defaults are now TechnoBase.FM, HardBase.FM, HouseTime.FM and TranceBase.FM.

## 2.2.0 – 2026-09-26

- **Role management in the dashboard:** create, edit (permissions with German explanations), move, delete roles and give them to or take them from members – with the same limits as in Discord: only below your own highest role, only grant permissions you have, staff and dashboard roles for administrators only. → [Dashboard: roles](Dashboard-Roles-EN)
- **Members:** search and profile (level, invites, cases, tickets, temporary roles, birthday); names and avatars instead of IDs in all lists, missing members are loaded, former members are marked. → [Dashboard: members](Dashboard-Member-Profiles-EN)
- **Radio:** create, edit, delete custom stations, with "Test stream" (test stream); available in `/radio`, the permanent radio and the station switch. Station URLs are also checked against internal targets in the general settings editor. → [Members & moderation](Dashboard-Members-EN#custom-stations)
- **Texts:** help texts in the settings editor re-checked against the code and made more specific (e.g. XP boost, escalation duration only for timeouts); wrong placeholder hints fixed – welcome `%user_mention%` etc., birthdays only `{{user}}`, ticket channel name `{user}`/`{id}`, voice channel `%user%`/`%user_id%`, bitrate in kbit/s.

## 2.1.1 – 2026-09-26

Security update following a security review of the dashboard. The protections at a glance: [Protection features](Security-EN), [permission model](Permissions-EN).

- **Roles:** every role Grumpy grants or that confers power (verification, birthday, invite/level rewards, ticket team) is checked on save like a direct grant and again before every automatic grant. Dashboard access roles count as dangerous. `role-toggle` commands only with "Manage Roles"; self-assignable roles never hand out roles that (meanwhile) carry dangerous permissions.
- **Pelican:** the API key is bound to the panel address (new address → enter the key again), `https://` only, administrators only. New environment variable `PELICAN_URL`.
- **Requests:** authentication, CSRF protection and rate limits apply to the endpoint actually called and before the request is processed; by default `trustProxy` now only trusts the Docker gateway; after login only redirects to the dashboard itself.
- **Images:** welcome background only via the protected fetch (`https://`), pixel limit 4096 × 4096, at most two previews at the same time.
- **Mentions:** the birthday text only pings the birthday person; ping roles (tickets, alert, existing announcements/feeds) are checked against the editor.
- **Permissions:** module settings per area (Moderation, Welcome, Minecraft administrators only), backup import respects the role hierarchy, ticket actions only for visible tickets, mod log per server, session only with a shared server (at most 5 per person).
- **Sessions:** IDs stored hashed only, 3-day idle limit, "Sign out everywhere" (log out everywhere), `__Host-` cookie – existing logins stay valid.
- **Smaller items:** blocked name patterns as wildcards (`*`, `?`) instead of regular expressions, no internal error texts and loopback targets for Minecraft, backup export via POST, no XP/bonus self-favouring, counters only with "Manage Channels", optional server allowlist (`dashboard.allowedGuildIds`), **reposting ticket panels** in the dashboard works again, real 404 for unknown file paths.

> **When updating:** convert old regex name patterns in `welcome.yml` to wildcards and set your own `sessionSecret` if needed. See [Update & deploy](Update-and-Deploy-EN).

## 2.1.0 – 2026-09-26

- **Web dashboard** with Discord login: overview with trends, module toggles and settings editor, tickets with transcripts, case history, giveaways, Minecraft control, content & automations, members & moderation, role permissions per area, server backup with import preview. → [Dashboard](Dashboard-EN)
- **New modules:** [Minecraft](GrumpyMinecraft-EN), [temporary roles](GrumpyTempRoles-EN), [invites](GrumpyInvites-EN), [embed builder](GrumpyEmbed-EN), [events](GrumpyEvents-EN), [announcements](GrumpyAnnouncements-EN), [giveaways](GrumpyGiveaways-EN), [server stats](GrumpyServerstats-EN), [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN)/[Twitch](GrumpyTwitch-EN), [triggers](GrumpyTriggers-EN) and the central [`/settings`](GrumpySettings-EN) command.
- **Extensions:** sticky roles, boost announcements, `/mod nuke`, `/mod purge`, `/mod slowmode`, URLhaus list matching, mod log search and export, leveling seasons, ticket statistics and more.
- Security audit implemented (including SSRF protection of the banner preview, stricter ticket and settings permissions).

## 2.0.0

Baseline of the 2.x series (last release tag `v2.0.0-build.31`, 2026-06-01).

## See also

- [Update & deploy](Update-and-Deploy-EN)
