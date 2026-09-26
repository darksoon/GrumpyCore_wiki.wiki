# GrumpyCore – Wiki

> 🇩🇪 [Deutsche Version](Home)

![Grumpy](images/grumpy-banner.webp)

**Grumpy** (GrumpyCore) is a self-hosted, modular Discord bot by **darksoon**, built for Minetechworld.de. It combines moderation, verification, tickets, community features, feeds and a Minecraft integration in one bot – and ships its own **web dashboard** with Discord login.

Each of the 28 modules can be switched on and off individually. You configure it through YAML files, slash commands or conveniently in the dashboard.

This wiki describes **version 2.2.1** (see [Changelog](Changelog-EN)).

---

## Quick start

1. **Install** – as a Pelican server, via Docker or natively with Node.js → [Installation](Installation-EN)
2. **Start and set up in the browser** – the [setup wizard](Setup-Wizard-EN) checks token and intents, invites the bot and sets up server and dashboard, no config editing needed. Classic way via file: [first setup](First-Setup-EN) and [configuration](Configuration-EN)
3. **Set up channels, roles and modules in the [dashboard](Dashboard-EN)** – or in `configs/config.yml`
4. **Set up modules** – e.g. [verification](GrumpyWelcome-EN), [tickets](GrumpyTickets-EN), [levels & XP](GrumpyLeveling-EN)

All commands at a glance: [Command reference](Command-Reference-EN). If something goes wrong: [Troubleshooting](Troubleshooting-EN).

---

## Modules

“Dashboard” tells you whether (and where) you can operate the module in the web dashboard. The dashboard UI is in German; the German menu names are given in quotes.

### Moderation & security

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Moderation](GrumpyMod-EN) | Warnings, timeouts, bans, auto-mod, anti-nuke, reports, server audit log | yes – “Module”, “Verwalten → Fallhistorie” | `/mod warn` |
| [Welcome](GrumpyWelcome-EN) | Greeting, verification with CAPTCHA, raid protection, sticky roles | yes – “Module → Willkommen” | `/welcome setup-verify` |

### Community & engagement

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Levels & XP](GrumpyLeveling-EN) | XP for messages and voice, rank cards, reward roles | yes – “Module”, “Mitglieder & Moderation → Level & XP” | `/rank` |
| [Self-assignable roles](GrumpyReactionRoles-EN) | Roles via buttons or select menus | yes – “Inhalte & Automationen → Selbst wählbare Rollen” | `/reactionrole panel create` |
| [Suggestions](GrumpySuggestions-EN) | Suggestions with voting and status | yes – “Mitglieder & Moderation → Vorschläge” | `/suggestion submit` |
| [Polls](GrumpyPolls-EN) | Polls with live results | yes – “Inhalte & Automationen → Inhalte erstellen” | `/poll create` |
| [Starboard](GrumpyStarboard-EN) | Collect popular messages | yes – “Mitglieder & Moderation → Sternwand” | `/starboard top` |
| [Giveaways](GrumpyGiveaways-EN) | Timed giveaways with reroll | yes – “Verwalten → Verlosungen” | `/giveaway start` |
| [Events](GrumpyEvents-EN) | Events with RSVPs and start ping | yes – “Inhalte & Automationen → Inhalte erstellen” | `/event create` |
| [Birthdays](GrumpyBirthdays-EN) | Congratulations and birthday role | yes – “Mitglieder & Moderation → Geburtstage” | `/birthday set` |
| [Invites](GrumpyInvites-EN) | Invite tracking, leaderboard, reward roles | yes – “Mitglieder & Moderation → Einladungen” | `/invites stats` |
| [Voice channels](GrumpyVoice-EN) | Join-to-create: a personal voice channel per user | yes – settings only (“Module”) | `/voice rename` |
| [Radio](GrumpyMusic-EN) | Internet radio in a voice channel, including 24/7 mode | yes – “Module”, “Mitglieder & Moderation → Radio” (incl. custom stations) | `/radio start` |

### Support

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Tickets](GrumpyTickets-EN) | Ticket panels, forms, claiming, transcripts, ratings | yes – “Module”, “Verwalten → Tickets” (incl. reposting panels) | `/tickets setup-panel` |
| [Help](GrumpyHelp-EN) | Automatically maintained help hub with module picker | yes – settings only (“Module”) | `/help` |

### Notifications & feeds

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Announcements](GrumpyAnnouncements-EN) | Scheduled and recurring announcements | yes – “Inhalte & Automationen → Inhalte erstellen” | `/announce create` |
| [News](GrumpyNews-EN) | Structured news posts via DM to the bot | yes – settings only (“Module”) | – (DM Grumpy) |
| [RSS](GrumpyRss-EN) | Post RSS/Atom feeds to channels | yes – “Inhalte & Automationen → Feeds” | `/rss add` |
| [YouTube](GrumpyYoutube-EN) | Notify about new videos | yes – “Inhalte & Automationen → Feeds” | `/youtube add` |
| [Twitch](GrumpyTwitch-EN) | Go-live notifications | yes – “Inhalte & Automationen → Feeds” | `/twitch add` |
| [Reminders](GrumpyReminders-EN) | Personal reminders via DM | no (personal command) | `/remind add` |

### Server tools

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Settings](GrumpySettings-EN) | Toggle modules and set channels via slash command | yes – “Module”, “Kanäle & Rollen” | `/settings show` |
| [Custom commands](GrumpyCommands-EN) | Self-defined commands (text, embed, role) | yes – “Inhalte & Automationen → Befehle & Trigger” | `/cc add` |
| [Triggers](GrumpyTriggers-EN) | Automatic replies to keywords | yes – “Inhalte & Automationen → Befehle & Trigger” | `/trigger add` |
| [Embed builder](GrumpyEmbed-EN) | Build embeds interactively, no JSON | yes – “Inhalte & Automationen → Inhalte erstellen” | `/embed build` |
| [Temporary roles](GrumpyTempRoles-EN) | Time-limited roles with automatic removal | yes – “Mitglieder & Moderation → Rollen auf Zeit” | `/temprole add` |
| [Server stats](GrumpyServerstats-EN) | Counters as channel names (members, boosts, players …) | yes – “Inhalte & Automationen → Server-Zähler” | `/serverstats add` |

### Dashboard features without a module

| Feature | Purpose | Dashboard | Command |
|---|---|---|---|
| [Roles](Dashboard-Roles-EN) | View, create, edit, move, delete and assign server roles | “Mitglieder & Moderation → Rollen” | – |
| [Members](Dashboard-Member-Profiles-EN) | Member list with search and profile (level, invites, cases, tickets, temporary roles, birthday) | “Mitglieder & Moderation → Mitglieder” | – |
| [Server backup](Dashboard-Backup-EN) | Export and import the server structure | “Server-Backup” | – |

![Dashboard overview with quick actions, key figures, trends and recent activity](images/dashboard/uebersicht.webp)

*Sample data: Dashboard overview with quick actions, key figures, trends and recent activity*

### Minecraft

| Module | Purpose | Dashboard | Key command |
|---|---|---|---|
| [Minecraft](GrumpyMinecraft-EN) | Server status, live status embed, start/stop messages, optional Pelican control | yes – “Module”, “Verwalten → Minecraft” | `/mc status` |

---

## Read on

- **Dashboard:** [Getting in & access](Dashboard-EN) · [Overview & trends](Dashboard-Overview-EN) · [Settings](Dashboard-Settings-EN) · [Content & automations](Dashboard-Content-EN) · [Members & moderation](Dashboard-Members-EN) · [Members](Dashboard-Member-Profiles-EN) · [Roles](Dashboard-Roles-EN) · [Minecraft](Dashboard-Minecraft-EN) · [Server backup](Dashboard-Backup-EN) · [Audit log](Dashboard-Audit-Log-EN)
- **Security & permissions:** [Permission model](Permissions-EN) · [Protection features](Security-EN)
- **Operations:** [Update & deploy](Update-and-Deploy-EN) · [Backups & logs](Backups-and-Logs-EN) · [Troubleshooting](Troubleshooting-EN) · [Changelog](Changelog-EN)

## Tech stack

| What | With |
|---|---|
| Framework | [Sapphire](https://sapphirejs.dev) + discord.js 14, TypeScript |
| Database | Prisma 7 with SQLite (libsql); the current build supports no other databases |
| Dashboard | Fastify inside the bot process, React UI, Discord OAuth2 |
| Languages | German and English (`language` in `config.yml`) |
| Source code | [GrumpyCore on Forgejo](https://dev.sven-neurath.de/darksoon/GrumpyCore) |
