# Dashboard: Members & moderation

> 🇩🇪 [Deutsche Version](Dashboard-Members)

This page describes the menu groups **Verwalten** (manage: tickets, case history, giveaways) and **Mitglieder & Moderation** (members & moderation: levels & XP, temporary roles, invites, starboard, suggestions, birthdays, radio). The Minecraft page from "Verwalten" has its own page: [Dashboard: Minecraft](Dashboard-Minecraft-EN).

All pages exist on every server; data is kept separate per server.

## Ground rule: area + Discord permission

To **view**, the respective area with "Lesen" (read) is enough ([dashboard access](Dashboard-EN#dashboard-access-area-permissions)). For **actions** you need "Bearbeiten" (edit) **and** the same Discord permission as for the matching slash command. If it is missing, the page says "Nur lesend — dir fehlt dafür das Recht „…“." (read only – you lack the permission …). Server owners and administrators may always do everything.

You pick members via a search field ("Name oder ID eingeben …" – enter name or ID). Durations are entered as in the command: `30m`, `2h`, `7d` or `1w`.

Every action ends up in the [audit log](Dashboard-Audit-Log-EN) and – for moderation actions – in the mod log as usual.

## Actions at a glance

| Page | Action | Required Discord permission |
|---|---|---|
| Tickets | view | see the ticket or transcript channel (admins: all) |
| Tickets | claim / unclaim | staff role of the ticket category (like the button) |
| Tickets | close, add/remove member | Manage Server |
| Case history | revoke warning | Moderate Members |
| Case history | warn, timeout | Moderate Members |
| Case history | kick | Kick Members |
| Case history | ban, temporary ban | Ban Members |
| Giveaways | start, end, reroll | area "Verlosungen: Bearbeiten" |
| Level & XP | adjust XP, XP boost, reward roles | Manage Server (reward roles on the main server only) |
| Temporary roles | grant, extend, revoke | Manage Roles |
| Invites | grant bonus | Manage Server |
| Starboard | remove entry | Manage Messages |
| Suggestions | change status | Manage Server or a staff role from the suggestion settings |
| Birthdays | remove birthday | Manage Server |
| Radio | switch station, control permanent radio | Manage Server |

---

## Verwalten (manage)

### Tickets

"Alle Tickets mit Formular, Bewertung und Transkript." (all tickets with form, rating and transcript)

- Filter **Alle / Offen / Geschlossen** (all / open / closed) and search by "#number, name, ID or close reason".
- The detail view shows **Ersteller** (creator), **Kategorie** (category), **Status**, **Erstellt** (created), **Geschlossen** (closed), **Übernommen von** (claimed by), **Schließgrund** (close reason), **Bewertung** (rating), **Formular-Antworten** (form answers) and the **Transkript** (transcript).
- You only see tickets whose ticket channel or transcript channel you can see in Discord. Administrators see all.
- The transcript is loaded from the stored transcript message and displayed isolated. It exists only for tickets closed after the dashboard was introduced. If the message was deleted, it says "Das Transkript ist nicht mehr abrufbar (Nachricht gelöscht?)."

**Actions** on open tickets: **Übernehmen** / **Freigeben** (claim / unclaim), **Schließen** (close, with reason; "the ticket is closed with a transcript and the channel is deleted shortly after") and **Mitglied hinzufügen / entfernen** (add / remove member).

Module: [Tickets](GrumpyTickets-EN).

### Fallhistorie (case history)

"Verwarnungen, Timeouts, Kicks und Banns – durchsuchbar nach Nutzer." (warnings, timeouts, kicks and bans – searchable by user)

- Search by username or Discord ID, filter by type (**Verwarnung** warning, **Timeout**, **Kick**, **Bann** ban, **Entbannung** unban, **Timeout beendet** timeout ended, **Verwarnung aufgehoben** warning revoked) and by active/inactive.
- Every case has an ID like `P-42`. Inactive cases are marked "(inaktiv)", time-limited ones "bis *date*" (until).
- **Aufheben** (revoke) on a warning is the same as `/mod unwarn` and requires "Moderate Members". Without it the page says you can view the cases but need "Moderate Members" to revoke warnings.

**Moderationsaktion ausführen** (run moderation action): **Verwarnen** (warn), **Timeout**, **Kicken** (kick), **Bannen** (ban), **Temporär bannen** (temp ban) – with member, reason, duration (timeout/temp ban) and optionally "delete messages from the last days". The same rules apply as for `/mod`: your permissions, role hierarchy, anti-nuke and escalation. The dashboard asks for confirmation before running it.

Module: [Moderation](GrumpyMod-EN).

### Giveaways

"Laufende und vergangene Verlosungen verwalten." (manage running and past giveaways)

- Lists **Laufend** (running) and **Beendet** (ended, the last 50) with prize, channel, number of winners, entries, end time and "Gestartet von" (started by).
- **Neue Verlosung** (new giveaway): channel, **Preis** (prize), **Anzahl Gewinner** (1–20 winners), **Ende** (end), optionally **Nur mit Rolle** (role required).
- **Jetzt beenden** (end now) draws the winners immediately and announces them in the channel. **Neu auslosen** (reroll) draws new winners for an ended giveaway. These match `/giveaway end` and `/giveaway reroll`.

Module: [Giveaways](GrumpyGiveaways-EN).

---

## Mitglieder & Moderation (members & moderation)

### Level & XP

"Rangliste, XP anpassen, XP-Boost und Belohnungsrollen." (leaderboard, adjust XP, XP boost and reward roles)

- **Leaderboard** with time range **Gesamt** (all time), **Woche** (week) or **Monat** (month) and member search.
- **XP anpassen** (adjust XP): **Hinzufügen** (give), **Abziehen** (take), **Setzen auf** (set to) or **Zurücksetzen** (reset) – like `/xp give|take|set|reset`. Afterwards you see the new total and the level change.
- **XP-Boost**: **Faktor** (multiplier, 0.1–10) and duration, **Boost starten** / **Boost beenden** – like `/xp boost` and `/xp boost-stop`.
- **Belohnungsrollen** (reward roles): which role is granted from which level. They are global (`leveling.yml`) and can only be changed on the main server. New roles must be below your highest role; only administrators may add roles with staff permissions. Whether lower rewards are kept is controlled by `stackRoles`.

Module: [Levels & XP](GrumpyLeveling-EN).

### Rollen auf Zeit (temporary roles)

"Befristete Rollen vergeben, verlängern und entziehen — mit denselben Regeln wie /temprole." (grant, extend and revoke temporary roles with the same rules as /temprole)

- List of all active temporary roles with member, role, **Läuft ab** (expires) and reason.
- **Rolle vergeben / verlängern** (grant / extend): member, role, duration, reason. Granting the same role again extends it.
- **Entziehen** (revoke) removes the role immediately.

Module: [Temporary roles](GrumpyTempRoles-EN).

### Einladungen (invites)

"Wer hat wie viele Mitglieder eingeladen (echte + Bonus-Einladungen)." (who invited how many members, real + bonus)

- Leaderboard (top 100) with **Echt** (real), **Bonus** and **Gesamt** (total).
- **Bonus-Einladungen vergeben** (grant bonus invites): positive = credit, negative = deduct (max. ±10,000). The bonus counts towards invite reward roles – like `/invites bonus`.

Module: [Invites](GrumpyInvites-EN).

### Sternwand (starboard)

"Die meistgesternten Nachrichten." (the most-starred messages)

- Time range **Gesamt** (all time), **30 Tage** or **7 Tage**, key figures (entries, stars, top author) and the top 50 with an **Öffnen** (open) link.
- **Entfernen** (remove): the entry is blocked permanently and the starboard message deleted. New stars will not re-post it – like `/starboard remove`.

Module: [Starboard](GrumpyStarboard-EN).

### Vorschläge (suggestions)

"Community-Vorschläge sichten und Status setzen — der Autor wird wie beim Befehl benachrichtigt." (review suggestions and set their status – the author is notified as with the command)

- Filter by status: **Offen** (pending), **Angenommen** (approved), **Abgelehnt** (denied), **In Arbeit** (in progress), **Umgesetzt** (implemented).
- **Status ändern** (change status) with optional note – like `/suggestion status`.

Module: [Suggestions](GrumpySuggestions-EN).

### Geburtstage (birthdays)

"Alle eingetragenen Geburtstage, sortiert nach dem nächsten." (all birthdays, sorted by the next one), with "heute" (today), "morgen" (tomorrow) or "in N Tagen" (in N days). **Entfernen** (remove) deletes a member's entry.

Module: [Birthdays](GrumpyBirthdays-EN).

### Radio

"Was läuft gerade, Sender wechseln und das Dauerradio steuern." (what's playing, switch station, control the permanent radio)

- **Läuft gerade** (now playing): station, channel, listener count, state (playing, paused, "paused (nobody listening)", buffering, waiting) and whether it is the **Dauerradio** (permanent radio) or "Gestartet per /radio" (started via /radio).
- **Sender wechseln** (switch station) for the current playback.
- **Dauerradio**: choose voice channel and station, **Einrichten & starten** (set up & start) or **Abschalten** (switch off) – like `/radio passive enable|disable`.

*Starting* the radio only works via `/radio start` from a voice channel. If the module is off, the page says "Das Musik-Modul ist deaktiviert." (music module disabled).

Module: [Radio](GrumpyMusic-EN).

## See also

- [Content & automations](Dashboard-Content-EN)
- [Permission model](Permissions-EN)
