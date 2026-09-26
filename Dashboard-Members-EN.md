# Dashboard: Members & moderation

> 🇩🇪 [Deutsche Version](Dashboard-Members)

This page describes the menu groups **Manage** (manage: tickets, case history, giveaways) and **Members & moderation** (members & moderation: levels & XP, temporary roles, invites, starboard, suggestions, birthdays, radio). The Minecraft page from "Manage" ([Dashboard: Minecraft](Dashboard-Minecraft-EN)) and the menu items **Members** (members, [Dashboard: members](Dashboard-Member-Profiles-EN)) and **Roles** (roles, [Dashboard: roles](Dashboard-Roles-EN)) have their own pages.

All pages exist on every server; data is kept separate per server.

## Ground rule: area + Discord permission

To **view**, the respective area with "View" (read) is enough ([dashboard access](Dashboard-EN#dashboard-access-area-permissions)). For **actions** you need "Edit" (edit) **and** the same Discord permission as for the matching slash command. If it is missing, the page says "Read-only — you lack the “…” permission." (read only – you lack the permission …). Server owners and administrators may always do everything.

You pick members via a search field ("Enter name or ID …" – enter name or ID). The search also finds members Grumpy doesn't currently hold in memory. Durations are entered as in the command: `30m`, `2h`, `7d` or `1w`.

**Names instead of IDs:** all lists (leaderboard, cases, tickets, giveaways, overview …) show names and avatars. Grumpy loads missing members before displaying them. People who have left the server appear greyed out with the badge **former** (former); if an ID cannot be resolved at all, it says "Unknown user" (unknown user; the ID is in the tooltip). Clicking a name opens the [member profile](Dashboard-Member-Profiles-EN).

Every action ends up in the [audit log](Dashboard-Audit-Log-EN) and – for moderation actions – in the mod log as usual.

## Actions at a glance

| Page | Action | Required Discord permission |
|---|---|---|
| Tickets | view | see the ticket or transcript channel (admins: all) |
| Tickets | claim / unclaim | staff role of the ticket category (like the button) |
| Tickets | close, add/remove member | Manage Server (only for tickets you can see) |
| Tickets | repost ticket panel | Manage Server |
| Case history | revoke warning | Moderate Members |
| Case history | warn, timeout | Moderate Members |
| Case history | kick | Kick Members |
| Case history | ban, temporary ban | Ban Members |
| Giveaways | start, end, reroll | area "Verlosungen: Bearbeiten" |
| Level & XP | adjust XP, XP boost, reward roles | Manage Server (reward roles on the main server only; not in your own favour) |
| Temporary roles | grant, extend, revoke | Manage Roles |
| Invites | grant bonus | Manage Server (no positive bonus to yourself) |
| Starboard | remove entry | Manage Messages |
| Suggestions | change status | Manage Server or a staff role from the suggestion settings |
| Birthdays | remove birthday | Manage Server |
| Radio | switch station, control permanent radio | Manage Server |
| Radio | add, edit, delete, test custom stations | Manage Server, main server only |
| Members | view list and profiles | area "Member profiles" – see [Dashboard: members](Dashboard-Member-Profiles-EN) |
| Roles | create, edit, move, delete, assign | Manage Roles – see [Dashboard: roles](Dashboard-Roles-EN) |

---

## Verwalten (manage)

### Tickets

"Alle Tickets, die du sehen darfst …" (all tickets you may see – with the form answers on opening, the rating at the end and the stored conversation)

![Ticket list with status, rating and ticket panels](images/dashboard/tickets-en.webp)

*Sample data: Ticket list with status, rating and ticket panels*

![Open ticket with actions and form answers](images/dashboard/ticket-offen-aktionen-en.webp)

*Sample data: Open ticket with actions and form answers*

![Closed ticket with rating and embedded transcript](images/dashboard/ticket-transkript-en.webp)

*Sample data: Closed ticket with rating and embedded transcript*

- Filter **Alle / Offen / Geschlossen** (all / open / closed) and search by "#number, name, ID or close reason".
- The detail view shows **Creator** (creator), **Category** (category), **Status**, **Created** (created), **Closed** (closed), **Claimed by** (claimed by), **Close reason** (close reason), **Rating** (rating), **Form answers** (form answers) and the **Transcript** (transcript).
- You only see tickets whose ticket channel or transcript channel you can see in Discord. Administrators see all.
- The transcript is loaded from the stored transcript message and displayed isolated. It exists only for tickets closed after the dashboard was introduced. If the message was deleted, it says "The transcript is no longer available (message deleted?)."

**Actions** on open tickets: **Claim** / **Unclaim** (claim / unclaim), **Close** (close, with reason; "the ticket is closed with a transcript and the channel is deleted shortly after") and **Add / remove member** (add / remove member). Like the detail view, these actions only work for tickets whose channel or transcript you can see.

#### Reposting ticket panels

Below the ticket list is the **Ticket panels** box: "Ein Panel ist die Nachricht mit dem Knopf zum Ticket-Open …" (a panel is the message with the button for opening a ticket; "Repost" restores it in the configured channel, e.g. after it was deleted or after changed settings). Every panel is listed with name, ID and channel; disabled panels carry the badge "deaktiviert" (disabled) and cannot be posted.

**Repost** (repost) matches `/tickets setup-panel` and needs the **Tickets** area ("Edit") plus "Manage Server". The result appears as a notice above the list and in the [audit log](Dashboard-Audit-Log-EN) ("Panel reposted"). In 2.1.0 the box returned a permission error for everyone; it works since 2.1.1.

Module: [Tickets](GrumpyTickets-EN).

### Fallhistorie (case history)

"Jede Verwarnung, jeder Timeout, Kick und Bann mit Grund und Moderator …" (every warning, timeout, kick and ban with reason and moderator; search for a person to see their history, or run an action directly)

![Case history with warnings, timeouts, kicks and bans](images/dashboard/faelle-en.webp)

*Sample data: Case history with warnings, timeouts, kicks and bans*

![“Take moderation action” dialog with a timeout](images/dashboard/faelle-aktion-en.webp)

*Sample data: “Take moderation action” dialog with a timeout*

- Search by username or Discord ID, filter by type (**Warning** warning, **Timeout**, **Kick**, **Ban** ban, **Unban** unban, **Timeout ended** timeout ended, **Warning revoked** warning revoked) and by active/inactive.
- Every case has an ID like `P-42`. Inactive cases are marked "(inaktiv)", time-limited ones "bis *date*" (until).
- **Revoke** (revoke) on a warning is the same as `/mod unwarn` and requires "Moderate Members". Without it the page says you can view the cases but need "Moderate Members" to revoke warnings.

**Take moderation action**: **Warn**, **Timeout**, **Kick**, **Ban**, **Temporary ban** – with member, reason, duration (timeout/temp ban) and optionally "delete messages from the last days". The same rules apply as for `/mod`: your permissions, role hierarchy, anti-nuke and escalation. The dashboard asks for confirmation before running it.

Module: [Moderation](GrumpyMod-EN).

### Giveaways

"Laufende und vergangene Verlosungen …" (running and past giveaways; you can end one early or draw new winners for an ended one)

![Giveaways: new giveaway, running and ended ones](images/dashboard/verlosungen-en.webp)

*Sample data: Giveaways: new giveaway, running and ended ones*

- Lists **Laufend** (running) and **Ended** (ended, the last 50) with prize, channel, number of winners, entries, end time and "Started by" (started by).
- **New giveaway** (new giveaway): channel, **Prize** (prize), **Number of winners** (1–20 winners), **Ends** (end), optionally **Required role** (role required).
- **End now** (end now) draws the winners immediately and announces them in the channel. **Reroll** (reroll) draws new winners for an ended giveaway. These match `/giveaway end` and `/giveaway reroll`.

Module: [Giveaways](GrumpyGiveaways-EN).

---

## Mitglieder & Moderation (members & moderation)

### Level & XP

"Wer wie viel XP gesammelt hat …" (who collected how much XP, adjust XP by hand, start a server-wide XP boost and define which role is granted from which level)

![Level & XP: leaderboard, XP adjustment, XP boost and reward roles](images/dashboard/leveling-rangliste-en.webp)

*Sample data: Level & XP: leaderboard, XP adjustment, XP boost and reward roles*

- **Leaderboard** with time range **All time** (all time), **Week** (week) or **Month** (month) and member search.
- **Adjust XP** (adjust XP): **Add** (give), **Subtract** (take), **Set to** (set to) or **Reset** (reset) – like `/xp give|take|set|reset`. If someone levels up that way, they get the level-up message and the reward roles due; if they drop, they lose reward roles they no longer earn. Afterwards you see the new total and the level change. The dashboard refuses **Add** (give) and **Set to** (set to) for your own account ("You can't reward your own account here – someone else has to do that." – you can't favour your own account, someone else has to do it), unless you are the server owner.
- **XP boost**: **Multiplier (0.1–10)** (multiplier) and duration, **Start boost** / **End boost** – like `/xp boost` and `/xp boost-stop`. The boost multiplies the XP of **all** members (messages and voice) for a limited time and is multiplied with channel and role factors; channels with factor 0 stay at 0. Only one boost runs at a time – a new one replaces the old. Example: factor 2 turns a message worth 20 XP into 40 XP.
- **Reward roles** (reward roles): which role is granted from which level. They are global (`leveling.yml`) and can only be changed on the main server. New roles must be below your highest role; only administrators may add roles with staff permissions. Whether earlier reward roles are kept when levelling up is controlled by the setting **Stack roles** (stack roles, `stackRoles`).

Module: [Levels & XP](GrumpyLeveling-EN).

### Rollen auf Zeit (temporary roles)

"Rollen, die nach einer festen Zeit automatisch wieder entfernt werden …" (roles removed automatically after a fixed time, e.g. "event winner" for 7 days; same person and same role extends the duration; same rules as /temprole)

![Temporary roles with expiry date](images/dashboard/temp-rollen-en.webp)

*Sample data: Temporary roles with expiry date*

- List of all active temporary roles with member, role, **Expires** (expires) and reason.
- **Grant / extend role** (grant / extend): member, role, duration, reason. Granting the same role again extends it.
- **Entziehen** (revoke) removes the role immediately.

Module: [Temporary roles](GrumpyTempRoles-EN).

### Einladungen (invites)

"Wer wie viele Mitglieder eingeladen hat …" (who invited how many members; "Regular" (real) only counts invitees who are still there and don't have a suspiciously new account; "Bonus" are points granted by hand)

![Invite leaderboard with real and bonus invites](images/dashboard/einladungen-en.webp)

*Sample data: Invite leaderboard with real and bonus invites*

- Leaderboard (top 100) with **Regular** (real), **Bonus** and **All time** (total).
- **Grant bonus invites** (grant bonus invites): positive = credit, negative = deduct (max. ±10,000). The bonus counts like real invites – including invite reward roles – like `/invites bonus`. You cannot give yourself a positive bonus here (except as the server owner).

Module: [Invites](GrumpyInvites-EN).

### Sternwand (starboard)

"Nachrichten mit genug ⭐-Reaktionen landen automatisch auf der Sternwand …" (messages with enough ⭐ reactions land on the starboard automatically; here you see the most popular and can block entries permanently)

![Starboard with statistics and entries](images/dashboard/sternwand-en.webp)

*Sample data: Starboard with statistics and entries*

- Time range **All time** (all time), **30 days** or **7 days**, key figures (entries, stars, top author) and the top 50 with an **Open** (open) link.
- **Remove** (remove): the entry is blocked permanently and the starboard message deleted. New stars will not re-post it – like `/starboard remove`.

Module: [Starboard](GrumpyStarboard-EN).

### Suggestions (suggestions)

"Suggestions aus der Community sichten und beantworten …" (review and answer community suggestions; on a status change the suggestion message is updated and the author notified by DM)

![Suggestions with status and notes](images/dashboard/vorschlaege-en.webp)

*Sample data: Suggestions with status and notes*

- Filter by status: **Open** (pending), **Angenommen** (approved), **Abgelehnt** (denied), **In Arbeit** (in progress), **Umgesetzt** (implemented).
- **Change status** (change status) with optional note – like `/suggestion status`.

Module: [Suggestions](GrumpySuggestions-EN).

### Geburtstage (birthdays)

"All birthdays registered via /birthday, next one first …" (all birthdays entered via /birthday, the next one first; on the day Grumpy congratulates in the configured channel), with "heute" (today), "morgen" (tomorrow) or "in N Tagen" (in N days). **Remove** (remove) deletes a member's entry.

![Birthday list, next one first](images/dashboard/geburtstage-en.webp)

*Sample data: Birthday list, next one first*

Module: [Birthdays](GrumpyBirthdays-EN).

### Radio

"See what is playing, switch stations, set up the 24/7 radio and add your own stations." (what's playing, switch station, set up the permanent radio and add your own stations)

![Radio: current station, permanent radio and station list](images/dashboard/radio-en.webp)

*Sample data: Radio: current station, permanent radio and station list*

- **Now playing** (now playing): station, channel, listener count, state (playing, paused, "paused (nobody listening)", buffering, waiting) and whether it is the **24/7 radio** (permanent radio) or "Gestartet per /radio" (started via /radio).
- **Switch station** (switch station) for the current playback. Since 2.2.1 Grumpy checks the new station first (address, safety check, response, audio). If it is not reachable, the current station keeps playing and you see e.g. "… ist gerade nicht erreichbar: die Stream-Adresse existiert nicht mehr (Sender eingestellt oder umgezogen?). Der bisherige Sender läuft weiter." (not reachable: the stream address no longer exists; the current station keeps playing) – then fix the URL under **Station** (stations) or delete the station.
- **24/7 radio**: choose voice channel and station, **Set up & start** (set up & start) or **Turn off** (switch off) – like `/radio passive enable|disable`.

*Starting* the radio only works via `/radio start` from a voice channel. If the module is off, the page says "The music module is disabled." (music module disabled).

#### Custom stations

The **Station** (stations) box: "Diese Sender stehen bei /radio start, beim Dauerradio und beim Senderwechsel zur Auswahl …" (these stations are available in /radio start, the permanent radio and the station switch; new stations are available everywhere immediately).

![Editing a station with a successful “Test stream” (test stream)](images/dashboard/radio-sender-test-en.webp)

*Sample data: Editing a station with a successful “Test stream” (test stream)*

- The list shows every station with name, short ID, description and colour. **Default** marks the bundled stations (TechnoBase.FM, HardBase.FM, HouseTime.FM, TranceBase.FM), **24/7 radio** the station the permanent radio plays.
- **Add station** (add station) / the pencil icon opens the form:

| Field | Meaning |
|---|---|
| Name | The station's name in `/radio` and in the dashboard (max. 80 characters). |
| Short ID (short ID) | Passed to `/radio start`, e.g. `radio-bob`. 1–32 characters, only `a–z`, `0–9`, `-` and `_`. Leave empty: derived from the name. Cannot be changed later. |
| Stream-URL | Direct audio link (MP3/AAC/OGG, e.g. from the station's "stream links" page) – not a web page. `http(s)` only, no credentials in the URL, the server must be publicly reachable. |
| Kurzbeschreibung (short description) | Shown in `/radio list`, max. 100 characters. |
| Farbe (colour) | Colour bar of the radio message in Discord (`#RRGGBB`). |

- **Test stream** (test stream) briefly connects to the URL (at most 6 seconds, every redirect is checked separately) and reports "Stream erreichbar" (stream reachable) with station name and bitrate if the station sends them – or "Stream nicht nutzbar: …" (stream not usable) with the reason (e.g. not an audio stream, HTTP error, no data, internal target).
- On save Grumpy checks the URL again; an internal or unresolvable address is not saved. At most **50 stations**.
- **Protected stations** – these cannot be deleted: the **last** remaining station, the **permanent radio's** station ("Choose a different station there first.") and the station **currently playing** ("Switch the station or stop the radio first.").

Stations are stored in `configs/modules/music.yml` under `presets` – the same list you see in the settings editor under **Modules → Radio**. Because it is global, stations can **only be edited on the main server** and only with "Manage Server" ("Stations apply to the whole bot and can only be edited on the main server."). Every change is recorded in the [audit log](Dashboard-Audit-Log-EN).

Module: [Radio](GrumpyMusic-EN).

## See also

- [Dashboard: members](Dashboard-Member-Profiles-EN) · [Dashboard: roles](Dashboard-Roles-EN)
- [Content & automations](Dashboard-Content-EN)
- [Permission model](Permissions-EN)
