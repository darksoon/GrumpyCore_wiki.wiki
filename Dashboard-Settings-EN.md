# Dashboard: Settings

> 🇩🇪 [Deutsche Version](Dashboard-Settings)

This page covers the three pages you use to configure Grumpy itself: **Modules** (modules), the per-module settings and **Channels & roles** (channels & roles).

## Global vs. main server

Grumpy has **one** configuration for all servers (`configs/config.yml` and `configs/modules/*.yml`). Therefore:

- Modules, module settings and channels & roles **apply to all servers** Grumpy runs on.
- You can only change them **while the main server** (`guildId` from `config.yml`) is selected. On other servers these menu items do not appear.
- The editor reminds you with "These settings apply to every server Grumpy is running on." (these settings apply to all servers).

Required areas: **Modules and settings** (modules and settings) for the module toggles, **Channels and roles** (channels and roles) for channels & roles. Since 2.1.1 a module's settings belong to **that module's area** (table below) – someone with "Tickets: Edit" can change the ticket settings but not the levelling settings. The security-critical modules **Moderation** (automod/anti-nuke), **Welcome** (verification) and **Minecraft** (Pelican) may only be changed by server owners and administrators. See [dashboard access](Dashboard-EN#dashboard-access-area-permissions).

## Modules

**Modules** shows each module as a tile with name, short description and toggle.

![Module tiles with toggles and links to their settings](images/dashboard/module-en.webp)

*Sample data: Module tiles with toggles and links to their settings*

- At the top: "x von y eingeschaltet" (x of y enabled), search (**Search modules …**) and filter **Alle / Ein / Aus** (all / on / off).
- The toggle sets `addons.<module>` in `config.yml`.
- **Settings** (settings) on the tile opens the editor – only for modules with their own YAML file.

> **Important:** Module toggles only take effect **after a bot restart**. The tile then shows "Saved — takes effect after the bot restarts." (saved – takes effect after a restart). This is the same behaviour as `/settings addon` ([settings via command](GrumpySettings-EN)).

A disabled module registers no commands and reacts to nothing. In the "Content & Automations" areas you can still view and edit entries of disabled modules – they only take effect once the module is on again.

## Module settings (editor)

These modules have a settings editor:

| Module in the dashboard | File | Area (edit required) | Wiki |
|---|---|---|---|
| Willkommen | `welcome.yml` | administrators only | [Welcome & verification](GrumpyWelcome-EN) |
| Moderation | `mod.yml` | administrators only | [Moderation](GrumpyMod-EN) |
| Tickets | `tickets.yml` | Tickets | [Tickets](GrumpyTickets-EN) |
| Voice channels | `voice.yml` | Modules and settings | [Voice channels](GrumpyVoice-EN) |
| Hilfe | `help.yml` | Modules and settings | [Help](GrumpyHelp-EN) |
| Radio | `music.yml` | Radio | [Radio](GrumpyMusic-EN) |
| Self-assignable roles | `reactionroles.yml` | Reaktionsrollen | [Self-assignable roles](GrumpyReactionRoles-EN) |
| Level & XP | `leveling.yml` | Levelsystem | [Levels & XP](GrumpyLeveling-EN) |
| Suggestions | `suggestions.yml` | Suggestions | [Suggestions](GrumpySuggestions-EN) |
| Umfragen | `polls.yml` | Inhalte erstellen | [Polls](GrumpyPolls-EN) |
| Sternwand | `starboard.yml` | Starboard | [Starboard](GrumpyStarboard-EN) |
| Geburtstage | `birthdays.yml` | Geburtstage | [Birthdays](GrumpyBirthdays-EN) |
| News | `news.yml` | Inhalte erstellen | [News](GrumpyNews-EN) |
| Einladungen | `invites.yml` | Einladungen | [Invites](GrumpyInvites-EN) |
| Minecraft | `minecraft.yml` | administrators only | [Minecraft](GrumpyMinecraft-EN) |

![“Levels & XP” settings editor with rank card preview and help texts](images/dashboard/einstellungen-leveling-en.webp)

*Sample data: “Levels & XP” settings editor with rank card preview and help texts*

All other modules keep their data in the database and are managed via commands or the areas under [Content & automations](Dashboard-Content-EN) and [Members & moderation](Dashboard-Members-EN).

### How the editor works

- The forms are **generated automatically from the same schemas** the bot uses to validate the YAML files at load time. What the dashboard accepts, the bot accepts too.
- Every field has a German label and help text. You also find the labels in the settings tables on the module pages.
- **Channel and role fields** are drop-downs with search. Lists (e.g. ticket categories, escalation steps) can be edited with **Add** (add), **Remove** (remove), **Move up** (up) and **Move down** (down).
- Colours have a colour picker, free-form structures a JSON field (validated: "Invalid JSON").
- With unsaved changes a bar appears at the bottom: "You have unsaved changes." with **Discard** (discard) and **Save** (save).

![“Welcome” settings editor with collapsible groups](images/dashboard/einstellungen-welcome-en.webp)

*Sample data: “Welcome” settings editor with collapsible groups*

### Live preview

| Where | Preview |
|---|---|
| Embed groups (e.g. welcome embed, ticket welcome) | Discord-like embed preview right in the browser |
| Banner groups (welcome/leave) | PNG banner rendered by the server using the **unsaved** values |
| Level & XP | "Vorschau Rank-Karte (mit deinen XP)" – rank card preview with your XP and the chosen accent colour |

![Welcome embed group with live preview](images/dashboard/einstellungen-welcome-embed-en.webp)

*Sample data: Welcome embed group with live preview*

![Welcome banner group with server-rendered preview](images/dashboard/einstellungen-welcome-banner-en.webp)

*Sample data: Welcome banner group with server-rendered preview*

A banner background image is only loaded from public `http(s)` addresses. Otherwise you see "Background image ignored: only public http(s) URLs are loaded." Previews are limited to 20 requests per minute.

### Saving and validation

- On save the server validates all values. Errors are marked at the field ("Please correct the highlighted fields."), and nothing is saved.
- Grumpy writes only changed values back to the YAML file. **Comments and order are preserved.** The write is atomic (temporary file, then rename).
- If the file currently contains invalid values (e.g. a bad manual edit), the editor says "The file currently contains invalid values. Saving will rewrite it with the values shown here." (the file will be rewritten with the values shown).
- **Roles that Grumpy grants later** are checked on save like a direct grant by you: reward roles in Level & XP (`roleRewards[].roleId`) and Invites (`rewardRoles[].roleId`), the birthday role (`roleId`) and the team roles of ticket categories (`staffRoleIds`). A **newly entered** role must be below your highest role and may neither carry staff permissions nor grant dashboard access (unless you are an administrator). Otherwise: "Rolle nicht vergebbar (…)" (role not grantable). Roles already stored don't block saving; at runtime Grumpy re-checks before every grant anyway.
- **Ping roles** of ticket categories (`pingRoleIds`): a new non-mentionable role (or @everyone) only with "Mention @everyone", otherwise "Rolle nicht pingbar (…)" (role not pingable).
- **Radio stations** (`presets[].url`): new or changed stream URLs must be `http(s)`, may not contain credentials and must point to public addresses – the same check as on the [radio page](Dashboard-Members-EN#custom-stations).
- **Minecraft:** `pelican.url` `https://` only; only administrators may change the `pelican` block.

### Secret values

Fields whose name ends in `apiKey`, `secret`, `token` or `password` (e.g. `pelican.apiKey` for Minecraft) are **never sent to the browser in plain text**. You see "Gespeichert (verborgen)" (saved, hidden) with the buttons **Change** (change) and **Keep** (keep). As long as you do not enter something new, the stored value stays unchanged. The audit log only shows "(geheim)" (secret).

Some secrets are bound to another field: the Pelican key belongs to `pelican.url`. If you change the address, you have to enter the key again ("After changing pelican.url, the key has to be entered again") – so a stored key never travels to another address.

### When does a change take effect?

| Change | Takes effect |
|---|---|
| Module settings | **immediately** – the bot re-reads the file on next access |
| Minecraft settings | immediately, the status service is restarted |
| Channels & roles | immediately |
| Dashboard access | immediately |
| Module on/off | only **after a bot restart** |

Panels that are already posted (verification, tickets, help) are not re-posted automatically when settings change. Use the module's commands for that (e.g. `/welcome setup-verify`, `/tickets setup-panel`, `/help redeploy`) – ticket panels can also be reposted directly in the dashboard under **Manage → Tickets → Ticket panels → Repost** ([Dashboard: members & moderation](Dashboard-Members-EN#reposting-ticket-panels)).

## Channels & roles

The **Channels & roles** page ("The basic settings several modules rely on …" – the basic settings several modules rely on, e.g. log, welcome and radio channel plus team and verification roles; applies to the whole bot) edits the `channels:` and `roles:` blocks of `config.yml`.

![“Channels & roles” page with channel and role assignments](images/dashboard/kanaele-rollen-en.webp)

*Sample data: “Channels & roles” page with channel and role assignments*

**Channels:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`. For `levelup` there is also **DM (direct message)**.

**Roles:**

| Label | Key | Purpose |
|---|---|---|
| Unverifiziert (unverified) | `roles.unverified` | role on join until verification |
| Mitglied (verifiziert) (member) | `roles.member` | role after verification |
| Alarm-Ping (alert ping) | `roles.alert-ping` | pinged on anti-nuke alerts |
| Support (Report-Buttons) | `roles.support` | may act on `/report` messages (up to 25 roles) |

On save Grumpy checks:

- Channels and roles must belong to this server ("Channel does not belong to this server" / "Role does not belong to this server").
- Every newcomer receives `roles.unverified` and `roles.member` automatically – a new role there is checked like a direct grant by you (below your highest role, no staff permissions, no dashboard access, unless you are an administrator). Before every grant Grumpy additionally checks on its own that the role is harmless.
- `roles.alert-ping` gets pinged – you may only enter a non-mentionable role with "Mention @everyone".

The meaning of each channel is described in [Configuration](Configuration-EN).

## Troubleshooting

**"Modules" and "Channels & roles" are missing from the menu** – You have not selected the main server, or you lack the "Modules and settings" or "Channels and roles" area.

**A module's settings cannot be saved (403)** – You lack "Edit" in that module's area (see the table above), or it is Moderation, Welcome or Minecraft – only administrators change those.

**"Rolle nicht vergebbar (…)" / "Rolle nicht pingbar (…)"** – See "Saving and validation" above: the new role is above your highest role, carries staff permissions or grants dashboard access, or is not mentionable.

**Module enabled, but commands are missing** – Restart the bot after toggling.

**Setting saved, panel still looks old** – Panels are not re-posted automatically, see above.

## See also

- [Configuration](Configuration-EN)
- [Settings via command (`/settings`)](GrumpySettings-EN)
- [Audit log](Dashboard-Audit-Log-EN)
