# Web dashboard

> 🇩🇪 [Deutsche Version](Dashboard)

The Grumpy dashboard is a browser interface for your bot. You sign in with your Discord account and manage almost everything Grumpy can do: switch modules on and off, edit settings, review tickets and cases, post content, manage roles and members, and handle levels, giveaways, radio stations, Minecraft servers and more.

Slash commands and the dashboard share the same logic. Whatever you do in the dashboard, Grumpy checks with the same rules as the command – including your real Discord permissions.

> **Note:** The dashboard UI is currently German only. This page quotes the German labels exactly as they appear, with an English translation in parentheses.

## Pages in this chapter

| Page | What it covers |
|---|---|
| [Overview & trends](Dashboard-Overview-EN) | A server's start page: key figures, trends, recent activity |
| [Settings](Dashboard-Settings-EN) | Modules on/off, module settings, channels & roles – global, via the main server |
| [Content & automations](Dashboard-Content-EN) | Embeds, announcements, events, polls, self-assignable roles, commands & triggers, feeds, server counters |
| [Members & moderation](Dashboard-Members-EN) | Tickets (incl. reposting panels), case history, giveaways, levels & XP, temporary roles, invites, starboard, suggestions, birthdays, radio (incl. custom stations) |
| [Members](Dashboard-Member-Profiles-EN) | Member list with search and a profile per person |
| [Roles](Dashboard-Roles-EN) | View, create, edit, move, delete and assign roles |
| [Minecraft](Dashboard-Minecraft-EN) | Live server status, start/stop/restart |
| [Server backup](Dashboard-Backup-EN) | Export the server structure and import it with a preview |
| [Audit log](Dashboard-Audit-Log-EN) | Where every dashboard change is recorded |

## Requirements

The dashboard runs inside the bot process – there is no extra service. It is **off** by default.

1. In the Discord Developer Portal, open your bot app → **OAuth2**, copy the client secret and add `<publicUrl>/auth/callback` under **Redirects** (e.g. `https://dash.example.org/auth/callback`).
2. Fill in the `dashboard:` block in `configs/config.yml`: `enabled: true`, `clientId`, `clientSecret`, `publicUrl` (details: [Configuration](Configuration-EN)). Instead of the file you can set the secrets through the environment variables `DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET` and optionally `DASHBOARD_SESSION_SECRET`.
3. Expose the port (default `3100`) through a reverse proxy with TLS at your `publicUrl`. The dashboard port itself should not be reachable directly from the internet. `X-Forwarded-For` is only trusted from addresses in `dashboard.trustProxy`.
4. Restart the bot. The log shows `[dashboard] listening on …`.

> If `clientId` or `clientSecret` is missing, the bot still starts – only the dashboard does not. The log then says `[dashboard] enabled but not started: …` with the reason.

The UI is built as part of `npm run build`. If it has not been built, the dashboard answers "Dashboard-UI ist nicht gebaut (npm run build:ui)". For deployment see [Update & deploy](Update-and-Deploy-EN).

## Signing in

1. Open your dashboard address and click **Sign in with Discord** (sign in with Discord).
2. Discord asks for the `identify` and `guilds` scopes (your name/avatar and your server list). Grumpy does not store any Discord token.
3. You stay signed in for up to **7 days** – if you don't use the dashboard for **3 days**, the session ends earlier. To sign out, open your account menu in the top right → **Sign out** (sign out); **Sign out everywhere** (log out everywhere) ends all your sessions on all devices.

![Grumpy dashboard sign-in page with a language selector](images/dashboard/login-en.webp)

*Sample data: Grumpy dashboard sign-in page with a language selector*

Only people who share at least one server with Grumpy can sign in (if `dashboard.allowedGuildIds` is set: one of the allowed ones). Each person has at most **5** concurrent sessions; a sixth sign-in ends the one unused for the longest time.

Login messages:

| Message | Meaning |
|---|---|
| "Die Anmeldung wurde abgebrochen." (login cancelled) | You clicked "Cancel" on Discord. |
| "The sign-in has expired or is invalid. Please try again." (expired or invalid) | The login was older than 10 minutes or was started in another tab. |
| "Discord rejected the sign-in. Please try again." (Discord rejected it) | Discord did not accept the code – usually a wrong client secret or a missing redirect. |
| "You are not on any server where Grumpy is running — there is nothing for you to manage here." (you are not on any server running Grumpy) | You share no (allowed) server with Grumpy. |

## Choosing a server

**Select a server** (choose server) lists every server where Grumpy is present **and** you have dashboard access (if `dashboard.allowedGuildIds` is set, only those servers). The server set as `guildId` in `config.yml` carries the **Main server** (main server) badge.

![Server selection with the main server and a second server](images/dashboard/server-auswahl-en.webp)

*Sample data: Server selection with the main server and a second server*

At the top of the sidebar you can switch servers at any time via **Switch server** (switch server).

### Main server and other servers

Grumpy is a self-hosted bot with **one** configuration. That has consequences:

| | Main server | Other servers |
|---|---|---|
| Modules on/off, module settings, channels & roles | editable | not shown – applies globally to all servers |
| Dashboard access (role rules) | configurable and effective | role rules do not apply here |
| Server backup | including bot settings | server structure only |
| Reward roles (levels & XP) | editable | read only |
| Custom radio stations | editable (Manage Server) | read only – apply globally |
| Minecraft server list and start/stop | list; control for administrators | not available |
| Tickets, cases, content, member areas | ✔ | ✔ (data kept separate per server) |

## Navigation

The sidebar only shows what you are allowed to see:

- **Dashboard** – the [overview](Dashboard-Overview-EN)
- **Modules** (modules), **Channels & roles** (channels & roles) – main server only ([Settings](Dashboard-Settings-EN))
- **Dashboard access** (dashboard access) – main server only, owners and administrators only (see below)
- **Server backup** – owners and administrators only ([Server backup](Dashboard-Backup-EN))
- **Manage** (manage): Tickets, Fallhistorie (case history), Verlosungen (giveaways), Minecraft
- **Content & Automations** (content & automations): Inhalte erstellen (create content), Self-assignable roles (self-assignable roles), Befehle & Trigger (commands & triggers), Feeds, Server Counters (server counters)
- **Members & moderation** (members & moderation): Mitglieder (members, [Dashboard: members](Dashboard-Member-Profiles-EN)), Rollen (roles, [Dashboard: roles](Dashboard-Roles-EN)), Level & XP, Rollen auf Zeit (temporary roles), Einladungen (invites), Sternwand (starboard), Suggestions (suggestions), Geburtstage (birthdays), Radio

![Overview on a smartphone](images/dashboard/mobil-uebersicht-en.webp)

*Sample data: Overview on a smartphone*

![Opened navigation menu on a smartphone](images/dashboard/mobil-menue-en.webp)

*Sample data: Opened navigation menu on a smartphone*

If an area is read-only for you, the page shows: "You have view-only access to this area. Changes require edit rights; some actions also need Discord permissions." (read access only; changes need edit rights, some actions additionally need Discord permissions).

The top right shows whether the bot is **Online** or **Offline**. The account menu there contains **Sign out** (sign out) and **Sign out everywhere** (log out everywhere).

## Dashboard access (area permissions)

Who may open the dashboard is configured under **Dashboard access** (main server only, server owners and administrators only). The rules are stored in `config.yml` under `dashboard.access` and take effect immediately.

![Dashboard access with per-role area permissions](images/dashboard/dashboard-zugriff-en.webp)

*Sample data: Dashboard access with per-role area permissions*

### Without role rules (default)

As long as **Enable role rules** (enable role rules) is off, server owners, administrators and members with **Manage Server** have full access to all areas. Everyone else does not see the server.

### With role rules

Once **Enable role rules** is on, only assigned roles have access. Server owners and administrators always keep full access. **Manage Server** alone is then **no longer** enough.

How to set it up:

1. **Add role …** (add role) – pick a Discord role (at most 30 roles, each only once; roles managed by integrations are not offered).
2. For each area choose **No access** (no access), **View** (read) or **Edit** (edit).
3. **Save changes** (save changes).

If someone has several of these roles, the permissions **add up**: the highest level per area wins.

| Area (German label) | Key | What it covers |
|---|---|---|
| Overview and statistics (overview & stats) | `overview` | overview, trends, activity |
| Modules and settings (modules & settings) | `modules` | modules on/off, banner preview, settings of voice channels and help |
| Channels and roles (channels & roles) | `core` | central channels and roles from `config.yml` |
| Tickets | `tickets` | ticket list, transcripts, ticket actions, reposting ticket panels, ticket settings |
| Moderation and cases (moderation & cases) | `cases` | case history, moderation actions |
| Verlosungen (giveaways) | `giveaways` | start, end, reroll giveaways |
| Minecraft-Status | `minecraft` | Minecraft page (settings administrators only) |
| Inhalte erstellen (create content) | `create` | send embeds, announcements, events, polls, settings of polls and news |
| Reaktionsrollen (reaction roles) | `reactionroles` | self-assignable roles and their settings |
| Commands and triggers (commands & triggers) | `commands` | custom commands, text triggers |
| Feeds | `feeds` | RSS, YouTube, Twitch |
| Counters (counters) | `counters` | server counters |
| Levelsystem (leveling) | `leveling` | levels & XP, rank card preview, levelling settings |
| Temporary roles (temporary roles) | `temproles` | temporary roles |
| Einladungen (invites) | `invites` | invites and their settings |
| Starboard | `starboard` | starboard and its settings |
| Suggestions (suggestions) | `suggestions` | suggestions and their settings |
| Geburtstage (birthdays) | `birthdays` | birthdays and their settings |
| Radio | `radio` | radio, custom stations, radio settings |
| Rollen verwalten (manage roles) | `roles` | [Roles](Dashboard-Roles-EN) |
| Mitgliederprofile (member profiles) | `members` | [Members](Dashboard-Member-Profiles-EN) (profile sections additionally follow the other areas) |

**View** (read) only allows viewing, **Edit** (edit) also allows changes.

Since 2.1.1 a **module's settings** belong to that module's area (see the column above). The settings of **Moderation**, **Welcome** and **Minecraft** may only be changed by server owners and administrators – whatever areas a role has. Roles that get access here count as staff roles everywhere: Grumpy never grants them automatically (self-assignable roles, rewards, role commands …), and only administrators may assign them or change their permissions.

> **Discord permissions apply on top.** An area permission only opens the page. For the actual action Grumpy checks your Discord permissions just like the slash command – e.g. "Manage Roles" for temporary roles, "Moderate Members" to revoke a warning, "Manage Messages" for polls. Details are on the individual pages and in the [permission model](Permissions-EN).

Example: your "Support" role gets **Tickets: Bearbeiten** and **Overview and statistics: Lesen**. Supporters then only see the overview and the tickets – and only tickets whose channel they can see in Discord.

## Version display

The bottom left of the sidebar shows the running version, e.g. `Grumpy v2.2.1 · 937016a`. The number comes from `package.json`, the short commit from the file `BUILD_COMMIT` (written during deployment, see [Update & deploy](Update-and-Deploy-EN)). Hover over it to see the build date. If the commit is missing, `BUILD_COMMIT` was not written during deployment.

## Deliberately not in the dashboard

- **Personal commands**: reminders (`/remind`), your own voice channel (`/voice …`), `/help`, `/rank` – these are meant for members in Discord.
- **Starting the radio**: start the radio with `/radio start` from a voice channel. In the dashboard you can switch the running station, control the permanent radio and maintain your own stations.
- **Check feed now**: only available as a command.
- **News**: runs as a DM dialogue with the bot, see [News](GrumpyNews-EN). The news settings are under Modules, though.
- **Server console** (`stop`, `help`): only in the Pelican console or the terminal.

## Security in brief

- Sign-in only via Discord OAuth2 and only with a shared server; session in a signed `httpOnly` cookie (`__Host-` prefix over HTTPS), 3-day idle limit, at most 5 sessions per person, "Sign out everywhere" (log out everywhere).
- Your permissions are re-checked against Discord on **every** request – if you remove someone's role, it takes effect immediately.
- Changes are protected against cross-site requests; login and API are rate-limited.
- Roles that Grumpy grants or pings are checked on save against **your** permissions – and again by Grumpy before every grant.
- Every change is logged ([audit log](Dashboard-Audit-Log-EN)).

More: [Protection features](Security-EN).

## New in 2.1.1 to 2.2.1

- **Role management** – [Dashboard: roles](Dashboard-Roles-EN)
- **Member profiles** and names instead of IDs in all lists – [Dashboard: members](Dashboard-Member-Profiles-EN)
- **Custom radio stations** with stream test; switching station checks the new station first – [Members & moderation](Dashboard-Members-EN#custom-stations)
- **Reposting ticket panels** works – [Members & moderation](Dashboard-Members-EN#reposting-ticket-panels)
- **Revised help texts** with correct placeholders in the settings editor
- **Security update** (per-module permissions, role grant checks, sessions) – [Protection features](Security-EN)

All details: [Changelog](Changelog-EN).

## See also

- [Configuration](Configuration-EN) – `dashboard:` block and environment variables
- [Permission model](Permissions-EN)
- [Troubleshooting](Troubleshooting-EN)
