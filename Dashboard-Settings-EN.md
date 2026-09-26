# Dashboard: Settings

> 🇩🇪 [Deutsche Version](Dashboard-Settings)

This page covers the three pages you use to configure Grumpy itself: **Module** (modules), the per-module settings and **Kanäle & Rollen** (channels & roles).

## Global vs. main server

Grumpy has **one** configuration for all servers (`configs/config.yml` and `configs/modules/*.yml`). Therefore:

- Modules, module settings and channels & roles **apply to all servers** Grumpy runs on.
- You can only change them **while the main server** (`guildId` from `config.yml`) is selected. On other servers these menu items do not appear.
- The editor reminds you with "Diese Einstellungen gelten für alle Server, auf denen Grumpy läuft." (these settings apply to all servers).

Required areas: **Module und Einstellungen** (modules, module settings) or **Kanäle und Rollen** (channels & roles). See [dashboard access](Dashboard-EN#dashboard-access-area-permissions).

## Modules

**Module** shows each module as a tile with name, short description and toggle.

- At the top: "x von y eingeschaltet" (x of y enabled), search (**Module suchen …**) and filter **Alle / Ein / Aus** (all / on / off).
- The toggle sets `addons.<module>` in `config.yml`.
- **Einstellungen** (settings) on the tile opens the editor – only for modules with their own YAML file.

> **Important:** Module toggles only take effect **after a bot restart**. The tile then shows "Gespeichert — wird nach einem Neustart des Bots wirksam." (saved – takes effect after a restart). This is the same behaviour as `/settings addon` ([settings via command](GrumpySettings-EN)).

A disabled module registers no commands and reacts to nothing. In the "Inhalte & Automationen" areas you can still view and edit entries of disabled modules – they only take effect once the module is on again.

## Module settings (editor)

These modules have a settings editor:

| Module in the dashboard | File | Wiki |
|---|---|---|
| Willkommen | `welcome.yml` | [Welcome & verification](GrumpyWelcome-EN) |
| Moderation | `mod.yml` | [Moderation](GrumpyMod-EN) |
| Tickets | `tickets.yml` | [Tickets](GrumpyTickets-EN) |
| Sprachkanäle | `voice.yml` | [Voice channels](GrumpyVoice-EN) |
| Hilfe | `help.yml` | [Help](GrumpyHelp-EN) |
| Radio | `music.yml` | [Radio](GrumpyMusic-EN) |
| Selbst wählbare Rollen | `reactionroles.yml` | [Self-assignable roles](GrumpyReactionRoles-EN) |
| Level & XP | `leveling.yml` | [Levels & XP](GrumpyLeveling-EN) |
| Vorschläge | `suggestions.yml` | [Suggestions](GrumpySuggestions-EN) |
| Umfragen | `polls.yml` | [Polls](GrumpyPolls-EN) |
| Sternwand | `starboard.yml` | [Starboard](GrumpyStarboard-EN) |
| Geburtstage | `birthdays.yml` | [Birthdays](GrumpyBirthdays-EN) |
| News | `news.yml` | [News](GrumpyNews-EN) |
| Einladungen | `invites.yml` | [Invites](GrumpyInvites-EN) |
| Minecraft | `minecraft.yml` | [Minecraft](GrumpyMinecraft-EN) |

All other modules keep their data in the database and are managed via commands or the areas under [Content & automations](Dashboard-Content-EN) and [Members & moderation](Dashboard-Members-EN).

### How the editor works

- The forms are **generated automatically from the same schemas** the bot uses to validate the YAML files at load time. What the dashboard accepts, the bot accepts too.
- Every field has a German label and help text. You also find the labels in the settings tables on the module pages.
- **Channel and role fields** are drop-downs with search. Lists (e.g. ticket categories, escalation steps) can be edited with **Hinzufügen** (add), **Entfernen** (remove), **Nach oben** (up) and **Nach unten** (down).
- Colours have a colour picker, free-form structures a JSON field (validated: "Ungültiges JSON").
- With unsaved changes a bar appears at the bottom: "Du hast ungespeicherte Änderungen." with **Verwerfen** (discard) and **Speichern** (save).

### Live preview

| Where | Preview |
|---|---|
| Embed groups (e.g. welcome embed, ticket welcome) | Discord-like embed preview right in the browser |
| Banner groups (welcome/leave) | PNG banner rendered by the server using the **unsaved** values |
| Level & XP | "Vorschau Rank-Karte (mit deinen XP)" – rank card preview with your XP and the chosen accent colour |

A banner background image is only loaded from public `http(s)` addresses. Otherwise you see "Hintergrundbild ignoriert: nur öffentliche http(s)-Adressen werden geladen." Previews are limited to 20 requests per minute.

### Saving and validation

- On save the server validates all values. Errors are marked at the field ("Bitte die markierten Felder korrigieren."), and nothing is saved.
- Grumpy writes only changed values back to the YAML file. **Comments and order are preserved.** The write is atomic (temporary file, then rename).
- If the file currently contains invalid values (e.g. a bad manual edit), the editor says "Die Datei enthält derzeit ungültige Werte. Beim Speichern wird sie mit den hier gezeigten Werten neu geschrieben." (the file will be rewritten with the values shown).
- New **reward roles** in Level & XP are only saved if you could grant the role yourself (below your highest role, no dangerous permissions for non-admins).

### Secret values

Fields whose name ends in `apiKey`, `secret`, `token` or `password` (e.g. `pelican.apiKey` for Minecraft) are **never sent to the browser in plain text**. You see "Gespeichert (verborgen)" (saved, hidden) with the buttons **Ändern** (change) and **Beibehalten** (keep). As long as you do not enter something new, the stored value stays unchanged. The audit log only shows "(geheim)" (secret).

### When does a change take effect?

| Change | Takes effect |
|---|---|
| Module settings | **immediately** – the bot re-reads the file on next access |
| Minecraft settings | immediately, the status service is restarted |
| Channels & roles | immediately |
| Dashboard access | immediately |
| Module on/off | only **after a bot restart** |

Panels that are already posted (verification, tickets, help) are not re-posted automatically when settings change. Use the module's commands for that (e.g. `/welcome setup-verify`, `/tickets setup-panel`, `/help redeploy`).

## Channels & roles

The **Kanäle & Rollen** page ("Zentrale Kanäle und Rollen des Hauptservers." – central channels and roles of the main server) edits the `channels:` and `roles:` blocks of `config.yml`.

**Channels:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`. For `levelup` there is also **DM (Direktnachricht)**.

**Roles:**

| Label | Key | Purpose |
|---|---|---|
| Unverifiziert (unverified) | `roles.unverified` | role on join until verification |
| Mitglied (verifiziert) (member) | `roles.member` | role after verification |
| Alarm-Ping (alert ping) | `roles.alert-ping` | pinged on anti-nuke alerts |
| Support (Report-Buttons) | `roles.support` | may act on `/report` messages (up to 25 roles) |

The meaning of each channel is described in [Configuration](Configuration-EN).

## Troubleshooting

**"Module" and "Kanäle & Rollen" are missing from the menu** – You have not selected the main server, or you lack the "Module und Einstellungen" or "Kanäle und Rollen" area.

**Module enabled, but commands are missing** – Restart the bot after toggling.

**Setting saved, panel still looks old** – Panels are not re-posted automatically, see above.

## See also

- [Configuration](Configuration-EN)
- [Settings via command (`/settings`)](GrumpySettings-EN)
- [Audit log](Dashboard-Audit-Log-EN)
