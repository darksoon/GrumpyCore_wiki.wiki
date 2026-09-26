# Permission model

> 🇩🇪 [Deutsche Version](Permissions)

Who may do what with Grumpy? This page explains the three layers: **Discord permissions** for slash commands, **role hierarchy and role safety** for everything that grants roles or acts on members, and **area permissions in the dashboard**. Per-command details are on the module pages.

## Slash commands: two checks

1. **Discord default permission:** every command ships with a default permission (e.g. "Manage Server"). Members without it don't see the command at all. Server admins can change this under **Server Settings → Integrations → Grumpy** per role or channel.
2. **Check in the code:** because the Discord default can be overridden, Grumpy checks the required permission itself on every run of sensitive commands and subcommands. Seeing a command does not automatically mean you may run it.

### Overview

| Command | Discord default | Additionally checked in code |
|---|---|---|
| `/mod` | Moderate Members | `kick`: Kick Members · `ban`/`tempban`/`softban`/`unban`: Ban Members · `clear`/`purge`: Manage Messages · `slowmode`/`nuke`: Manage Channels · `reload`: Manage Server |
| `/report` | Everyone | – |
| `/welcome` | Manage Server | everything except `preview-*`: Manage Server |
| `/settings` | Administrator | – |
| `/tickets` | Manage Server | – |
| `/ticket` | Everyone | ticket creator or staff roles of the ticket category (`staffRoleIds`) |
| `/announce`, `/embed`, `/event` | Manage Server | Manage Server |
| `/giveaway`, `/rss`, `/youtube`, `/twitch`, `/serverstats`, `/xp`, `/botstatus` | Manage Server | – |
| `/reactionrole` | Manage Roles | role safety (see below) |
| `/temprole` | Manage Roles | Manage Roles + role safety |
| `/cc` | Everyone | `add`/`edit`/`delete`: Manage Server; creating a `role-toggle` additionally Manage Roles |
| `/cmd` | Everyone | role restriction configured per command |
| `/trigger` | Everyone | `add`/`remove`: Manage Server |
| `/help` | Everyone | `redeploy`/`reload`: Manage Server |
| `/birthday` | Everyone | `reload`: Manage Server |
| `/invites` | Everyone | `bonus`/`reload`: Manage Server |
| `/mc` | Everyone | `setup …`: Manage Server |
| `/radio` | Everyone | `passive …`/`reload`: Manage Server; stopping/taking over someone else's playback only from the same voice channel or with Manage Server |
| `/voice` | Everyone | only for your own channel; `reload`: Manage Server |
| `/poll` | Everyone | `create`/`end`: Manage Messages |
| `/starboard` | Everyone | `remove`: Manage Messages |
| `/suggestion` | Everyone | `status`: Manage Server or a staff role from `suggestions.staffRoles` |
| `/remind`, `/rank`, `/leaderboard`, `/ping` | Everyone | – |

The complete command list is in the [command reference](Command-Reference-EN).

## Role hierarchy

For mod actions against members (warn, timeout, kick, ban) – via command and dashboard alike:

- Your highest role must be **above** the target's highest role. The server owner is exempt.
- Grumpy's highest role must be above the target as well.
- You cannot punish yourself, bots or the server owner.
- Automatic escalation after a manual warning only goes up to the punishment you could impose yourself.

## Role safety

When Grumpy grants roles on behalf of others – for [self-assignable roles](GrumpyReactionRoles-EN), [temporary roles](GrumpyTempRoles-EN), role commands from [custom commands](GrumpyCommands-EN) and the matching dashboard areas – Grumpy checks during setup:

1. Never `@everyone` and never integration-managed roles.
2. Grumpy needs "Manage Roles" and the role must be **below** Grumpy's highest role.
3. The role must be below **your** highest role (server owner exempt).
4. Roles with **dangerous permissions** – or with dashboard access, see below – may only be set up by an Administrator (or the owner).

The same check applies on save to **all settings through which Grumpy grants roles automatically**: `roles.unverified` and `roles.member` (verification), `roleId` (birthdays), `roleRewards[].roleId` (levels), `rewardRoles[].roleId` (invites) and `staffRoleIds` (ticket categories). Newly entered roles are checked; roles already present don't block saving.

**Runtime check:** because roles can change later, Grumpy re-checks before **every** automatic grant – on verification, birthday, level and invite rewards, a click on a self-assignable role and `role-toggle` commands. Never granted then: unknown roles, `@everyone`, managed roles, roles above Grumpy, and roles with dangerous permissions or dashboard access.

**`role-toggle`** (role on/off via `/cmd`) may only be created by members who have "Manage Roles" themselves – afterwards anyone using the command can give themselves the role.

**Dangerous permissions** are: Administrator, Manage Server, Manage Roles, Manage Channels, Manage Webhooks, Manage Messages, Ban Members, Kick Members, Moderate Members, Mention @everyone/@here.

**Dashboard roles count as dangerous.** Roles that receive areas under **Dashboard-Zugriff** carry no Discord permissions but allow changes to the bot. Grumpy therefore treats them everywhere like roles with dangerous permissions: no self-assignment, no reward, no sticky restore, assigning and editing by administrators only.

[Sticky roles](GrumpyWelcome-EN) never restore such roles – not even to former admins.

## Role pings

When you configure Grumpy to ping a role later (announcements, feeds …), you must be allowed to ping that role yourself: `@everyone`, `@here` and non-mentionable roles require "Mention @everyone, @here and All Roles". This applies to announcements, feeds (RSS, YouTube, Twitch), the ping roles of ticket categories (`pingRoleIds`) and `roles.alert-ping`. When you edit an announcement or feed, the ping role already stored is checked against you as well.

## Staff roles in `config.yml`

| Key | Purpose |
|---|---|
| `roles.support` | Roles allowed to use the buttons on `/report` reports (in addition to Moderate Members). Timeout/kick/ban still require the matching Discord permission on the clicker. **Not** used for tickets. |
| `roles.alert-ping` | Pinged on an anti-nuke alert. |
| `roles.unverified`, `roles.member` | Roles of the [verification](GrumpyWelcome-EN). |

Ticket access is set per category via `staffRoleIds` (see [Tickets](GrumpyTickets-EN)).

## Dashboard access

### Who gets in?

The dashboard re-checks your permissions against Discord on **every** request – a removed role takes effect immediately, without a new login.

| Mode | Who has access |
|---|---|
| **Role rules off** (default) | Server owner, administrators and members with "Manage Server" – full access each. |
| **Role rules on** (main server only) | Server owner and administrators keep full access. Everyone else only through assigned roles, and only for the granted areas. "Manage Server" alone is no longer enough. |

You configure the role rules under **Dashboard-Zugriff** (dashboard access; only on the main server and only visible to owners/administrators). They are stored in `config.yml` under `dashboard.access` (max. 30 roles). On other servers Grumpy is in, "role rules off" always applies.

### Areas and levels

Each role gets **No access**, **Read** or **Edit** per area. If someone has several roles, the highest level wins.

| Area (key) | In the dashboard |
|---|---|
| Overview and statistics (`overview`) | Dashboard home, trends |
| Modules and settings (`modules`) | Modules (toggles) and settings editor |
| Channels and roles (`core`) | Channels & roles |
| Tickets (`tickets`) | Manage → Tickets |
| Moderation and cases (`cases`) | Manage → Case history, mod actions |
| Giveaways (`giveaways`) | Manage → Giveaways |
| Minecraft status (`minecraft`) | Manage → Minecraft |
| Create content (`create`) | Embeds, announcements, events, polls |
| Reaction roles (`reactionroles`) | Self-assignable roles |
| Commands and triggers (`commands`) | Custom commands, triggers |
| Feeds (`feeds`) | RSS, YouTube, Twitch |
| Counters (`counters`) | Server counters |
| Leveling (`leveling`) | Levels & XP |
| Temporary roles (`temproles`) | Temporary roles |
| Invites (`invites`) | Invites |
| Starboard (`starboard`) | Starboard |
| Suggestions (`suggestions`) | Suggestions |
| Birthdays (`birthdays`) | Birthdays |
| Radio (`radio`) | Radio, custom stations |
| Rollen verwalten (`roles`) | [Roles](Dashboard-Roles-EN) |
| Mitgliederprofile (`members`) | [Members](Dashboard-Member-Profiles-EN) |

**Owners and administrators only:** dashboard access and server backup.

**Main server only:** modules (toggles and settings), channels & roles, dashboard access and custom radio stations. These settings apply globally to the whole bot.

**Module settings per area:** since 2.1.1 a module's settings belong to its area – Tickets to "Tickets", Levels & XP to "Levelsystem", Radio to "Radio", polls and news to "Inhalte erstellen" and so on (table in [Dashboard: settings](Dashboard-Settings-EN)). Voice channels and help belong to "Module und Einstellungen". **Moderation, Welcome and Minecraft** can only be changed by owners and administrators – they cover automod/anti-nuke, verification and the Pelican access.

### Managing roles in the dashboard

On the [roles](Dashboard-Roles-EN) page Discord's rules apply, checked against your real permissions:

- You need "Manage Roles" (implicit for owner/administrator), and so does Grumpy.
- The affected role **and** the new position are below your highest role (owner exempt) **and** below Grumpy's highest role.
- You can only give a role permissions you have yourself. Dangerous permissions are only granted by an administrator – even someone who holds them individually may not pass them on.
- Only administrators assign roles with dangerous permissions or dashboard access and change their permissions.
- Managed roles (bots, integrations, booster) are read-only; for `@everyone` only the permissions can be changed.

### Further limits in the dashboard

- **No self-favouring:** giving/setting XP and positive bonus invites don't work on your own account (except for the owner).
- **Counters** rename channels and therefore require "Manage Channels".
- **Ticket actions** (close, add/remove members) only for tickets whose channel or transcript you can see.
- **Backup import** does not change roles at or above your highest role and doesn't move any there (owner exempt).
- **Member profiles** only show a section (cases, tickets, levels …) if you may read the corresponding area.
- **Overview:** activity only appears from areas you may read; dashboard changes are only visible to administrators.

### Discord permissions still apply

An area permission only opens the page. The action itself is checked against your real Discord permissions – exactly like the slash command. Example: with "Edit" on moderation and cases but without "Ban Members" you can't ban anyone in the dashboard.

More: [Dashboard – getting in & access](Dashboard-EN).

## Grumpy's own permissions

For everything to work, Grumpy needs suitable permissions on the server (including Manage Roles, Manage Channels, Kick/Ban/Moderate Members, Manage Messages, View Audit Log, Connect/Speak for the radio) and a role as high as possible in the role list. The invite link is described in [First setup](First-Setup-EN).

## See also

- [Protection features](Security-EN)
- [Moderation](GrumpyMod-EN)
- [Dashboard](Dashboard-EN)
