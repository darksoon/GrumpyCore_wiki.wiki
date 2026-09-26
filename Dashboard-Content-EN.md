# Dashboard: Content & automations

> 🇩🇪 [Deutsche Version](Dashboard-Content)

The menu group **Inhalte & Automationen** (content & automations) bundles everything Grumpy posts or does automatically. These pages exist on **every** server; data is kept separate per server.

| Menu item | Area (dashboard access) | Modules |
|---|---|---|
| Inhalte erstellen (create content) | Inhalte erstellen | [Embed builder](GrumpyEmbed-EN), [Announcements](GrumpyAnnouncements-EN), [Events](GrumpyEvents-EN), [Polls](GrumpyPolls-EN) |
| Selbst wählbare Rollen (self-assignable roles) | Reaktionsrollen | [Self-assignable roles](GrumpyReactionRoles-EN) |
| Befehle & Trigger (commands & triggers) | Befehle und Trigger | [Custom commands](GrumpyCommands-EN), [Triggers](GrumpyTriggers-EN) |
| Feeds | Feeds | [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN), [Twitch](GrumpyTwitch-EN) |
| Server-Zähler (server counters) | Zähler | [Server stats](GrumpyServerstats-EN) |

## General rules

- **Same rules as the command.** Grumpy checks your real Discord permissions, exactly like the slash command.
- **Target channel:** text or announcement channels only. Grumpy needs "View Channel", "Send Messages" and (for embeds) "Embed Links" there – **and you yourself** must be allowed to write there. Otherwise you get e.g. "Du darfst in diesem Kanal selbst nicht schreiben." (you may not write in this channel).
- **Ping roles:** you may only set a non-mentionable role or @everyone as ping role if you have "Mention @everyone". This also applies when **editing**: if you only change the channel or text of an announcement or feed, Grumpy checks the ping role already stored against your permissions.
- **Disabled modules:** entries can be viewed and edited but only take effect once the module is switched on again under "Module". New feeds, announcements, events, polls, counters and giveaways cannot be created while the module is off.
- Every change is recorded in the [audit log](Dashboard-Audit-Log-EN).

## Create content

"Embeds senden, Ankündigungen planen, Events und Umfragen starten." The page has four tabs.

### Embed senden (send embed)

Build an embed with **Titel** (title), **Beschreibung** (description), **Farbe** (colour), **Titel-Link** (title link), **Bild-URL** (image URL), **Vorschaubild-URL** (thumbnail URL), **Fußzeile** (footer), **Autor** (author), **Felder** (fields: name, value, "nebeneinander" = inline) and **Zeitstempel anzeigen** (show timestamp). A preview is shown on the right. **Senden** (send) posts it to the chosen channel. The same checks apply as for `/embed` ([Embed builder](GrumpyEmbed-EN)).

![“Inhalte erstellen” → send embed, with preview](images/dashboard/erstellen-embed.webp)

*Sample data: “Inhalte erstellen” → send embed, with preview*

### Ankündigungen (announcements)

**Neue Ankündigung** (new announcement): channel, text (up to 1800 characters), optional ping role, time and **Wiederholung** (repeat: einmalig/once, täglich/daily, wöchentlich/weekly, monatlich/monthly). Scheduled announcements can be edited or cancelled (**Abbrechen**). See [Announcements](GrumpyAnnouncements-EN).

### Events

**Neues Event** (new event): channel, title, description, **Beginn** (start), **Max. Teilnehmer (0 = unbegrenzt)** (max participants, 0 = unlimited). The list shows the sign-ups. **Absagen** (cancel) deletes the event message. See [Events](GrumpyEvents-EN).

### Umfragen (polls)

**Neue Umfrage** (new poll): channel, question, 2–10 answers, duration in hours (0 = maximum from the poll settings, or unlimited). Running polls can be ended (**Beenden**). Creating and ending polls requires "Manage Messages". See [Polls](GrumpyPolls-EN).

> Giveaways are started under **Verwalten → Verlosungen**, see [Members & moderation](Dashboard-Members-EN#giveaways).

## Self-assignable roles

"Mitglieder wählen ihre Rollen über Schaltflächen oder Auswahlmenüs selbst." (members pick their roles via buttons or select menus)

![Self-assignable roles: panel with a button group and a select-menu group](images/dashboard/reaction-roles.webp)

*Sample data: Self-assignable roles: panel with a button group and a select-menu group*

1. **Neues Panel** (new panel): channel, title, description, colour.
2. **Gruppe hinzufügen** (add group): display **Buttons** or **Auswahlmenü** (select menu), heading, **Max. Auswahl (0 = unbegrenzt)** (max selections), **Pflicht-Rolle** (required role – only members with it may choose), menu placeholder.
3. **Rolle hinzufügen** (add role): role, label, emoji, description (select menu only), button colour (blue, grey, green, red).
4. Adjust the order with **Nach oben/Nach unten** (up/down).
5. **Posten** (post) sends the panel to the channel. After later changes use **Aktualisieren** (update). If you changed the channel, the panel shows "Kanal geändert – Panel bitte neu posten." (channel changed – please re-post).

Editing requires "Manage Roles". Without it you can only view the panels. Roles with dangerous permissions or roles above your highest role are rejected. See [Self-assignable roles](GrumpyReactionRoles-EN).

## Commands & triggers

"Eigene /cmd-Befehle und automatische Antworten auf Stichwörter." (own /cmd commands and automatic replies to keywords)

![Custom commands with text, embed and role-toggle commands](images/dashboard/befehle-trigger.webp)

*Sample data: Custom commands with text, embed and role-toggle commands*

### Tab "Eigene Befehle" (custom commands)

**Neuer Befehl** (new command) with:

| Field | Meaning |
|---|---|
| Name (a–z, 0–9, _ -) | called as `/cmd <name>`, max. 32 characters |
| Art (type) | **Text**, **Embed (JSON)** or **Rolle an/aus** (role toggle) – cannot be changed after creation |
| Antwort (response) | text, embed JSON or the role that is toggled |
| Beschreibung (description) | short explanation (max. 100 characters) |
| Nur für diese Rollen (leer = alle) | who may use the command (empty = everyone) |

Only members with "Manage Roles" may create a **Rolle an/aus** command. The role must not have dangerous permissions, must not grant dashboard access and must be below Grumpy's and your highest role. The list shows how often a command was used. See [Custom commands](GrumpyCommands-EN).

### Tab "Text-Trigger"

**Neuer Trigger** (new trigger): keyword, **Auslösen bei** (trigger on) "genau diesem Text" (exactly this text) or "Text enthält Stichwort" (text contains keyword), **Antwort-Art** (response type) text or embed (JSON: title, description, color), response. At most 50 triggers per server ("x von 50 Triggern"). See [Triggers](GrumpyTriggers-EN).

## Feeds

"Neue Beiträge, Videos und Livestreams automatisch posten." (post new articles, videos and live streams automatically)

![Feeds for RSS, YouTube and Twitch](images/dashboard/feeds.webp)

*Sample data: Feeds for RSS, YouTube and Twitch*

| Kind | Input |
|---|---|
| RSS / Atom | feed URL, channel, ping role |
| YouTube | YouTube channel ID (UC…) or channel link, display name, channel, ping role |
| Twitch | Twitch name or link, channel, ping role |

Existing feeds can be edited (channel, ping role, display name) or deleted. The list shows failures, whether a feed is **pausiert** (paused) and, for Twitch, whether the channel is **LIVE** right now.

Twitch requires `twitchClientId` and `twitchClientSecret` in the [configuration](Configuration-EN). If they are missing, the entry is still saved, with a note that live detection only starts once they are set.

"Check feed now" is only available as a command. Details: [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN), [Twitch](GrumpyTwitch-EN).

## Server counters

"Kanalnamen als Live-Zähler (z. B. Mitglieder oder Minecraft-Spieler). Aktualisierung alle 10 Minuten." (channel names as live counters, updated every 10 minutes)

![Server counters for members and Minecraft players](images/dashboard/zaehler.webp)

*Sample data: Server counters for members and Minecraft players*

**Zähler anhängen** (attach counter): pick a voice or text channel, then **Was wird gezählt?** (what is counted?) and the **Vorlage** (template; `{count}` is replaced, max. 90 characters).

| Type | Default template |
|---|---|
| Mitglieder gesamt (all members) | `👥 Members: {count}` |
| Menschen (ohne Bots) (humans) | `🙋 Humans: {count}` |
| Bots | `🤖 Bots: {count}` |
| Server-Boosts | `💎 Boosts: {count}` |
| Minecraft-Spieler (alle Server) (Minecraft players) | `🎮 Minecraft: {count} online` |

Grumpy needs "Manage Channels" in that channel, otherwise you see "Grumpy braucht in diesem Kanal „Kanäle verwalten“." Because counters rename channels, **you** also need "Manage Channels" to attach, change and remove them (when attaching, in the chosen channel); otherwise: "Zähler benennen Kanäle um — dafür brauchst du „Kanäle verwalten“." New counters show "Erste Umbenennung folgt mit dem nächsten Durchlauf." (first rename follows with the next run). See [Server stats](GrumpyServerstats-EN).

## See also

- [Members & moderation](Dashboard-Members-EN)
- [Dashboard – getting in & access](Dashboard-EN)
