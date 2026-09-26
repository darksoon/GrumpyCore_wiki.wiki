# Web-Dashboard

> 🇬🇧 [English version](Dashboard-EN)

Das Grumpy-Dashboard ist eine Browser-Oberfläche für deinen Bot. Du meldest dich mit deinem Discord-Konto an und verwaltest dort fast alles, was Grumpy kann: Module an- und ausschalten, Einstellungen bearbeiten, Tickets und Fälle ansehen, Inhalte posten, Rollen und Mitglieder verwalten, Level, Verlosungen, Radio-Sender, Minecraft-Server und mehr.

Slash-Befehle und Dashboard nutzen dieselbe Logik. Was du im Dashboard tust, prüft Grumpy mit denselben Regeln wie beim Befehl – inklusive deiner echten Discord-Rechte.

## Inhalt dieses Kapitels

| Seite | Worum es geht |
|---|---|
| [Übersicht & Trends](Dashboard-Overview) | Startseite eines Servers: Kennzahlen, Entwicklung, letzte Aktivität |
| [Einstellungen](Dashboard-Settings) | Module an/aus, Modul-Einstellungen, Kanäle & Rollen – global über den Hauptserver |
| [Inhalte & Automationen](Dashboard-Content) | Embeds, Ankündigungen, Events, Umfragen, Selbst wählbare Rollen, Befehle & Trigger, Feeds, Server-Zähler |
| [Mitglieder & Moderation](Dashboard-Members) | Tickets (inkl. Panels neu posten), Fallhistorie, Verlosungen, Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio (inkl. eigener Sender) |
| [Mitglieder](Dashboard-Member-Profiles) | Mitgliederliste mit Suche und Profil je Person |
| [Rollen](Dashboard-Roles) | Rollen ansehen, anlegen, bearbeiten, verschieben, löschen und vergeben |
| [Minecraft](Dashboard-Minecraft) | Live-Status der Server, Starten/Stoppen/Neustarten |
| [Server-Backup](Dashboard-Backup) | Serverstruktur exportieren und mit Vorschau importieren |
| [Audit-Log](Dashboard-Audit-Log) | Wo jede Dashboard-Änderung protokolliert wird |

## Voraussetzungen

Das Dashboard läuft im Bot-Prozess selbst – es gibt keinen zusätzlichen Dienst. Standardmäßig ist es **aus**.

1. Im Discord Developer Portal bei deiner Bot-App unter **OAuth2** das Client Secret kopieren und unter **Redirects** `<publicUrl>/auth/callback` eintragen (z. B. `https://dash.example.org/auth/callback`).
2. In `configs/config.yml` den Block `dashboard:` ausfüllen: `enabled: true`, `clientId`, `clientSecret`, `publicUrl` (Details: [Konfiguration](Configuration)). Die Secrets kannst du stattdessen auch über die Umgebungsvariablen `DASHBOARD_CLIENT_ID`, `DASHBOARD_CLIENT_SECRET` und optional `DASHBOARD_SESSION_SECRET` setzen.
3. Den Port (Standard `3100`) per Reverse-Proxy mit TLS unter deiner `publicUrl` erreichbar machen. Der Dashboard-Port selbst sollte nicht direkt aus dem Internet erreichbar sein. `X-Forwarded-For` wird nur von Adressen aus `dashboard.trustProxy` akzeptiert.
4. Bot neu starten. Im Log erscheint `[dashboard] listening on …`.

> Fehlen `clientId` oder `clientSecret`, startet der Bot trotzdem – nur das Dashboard nicht. Im Log steht dann `[dashboard] enabled but not started: …` mit dem Grund.

Die Oberfläche wird bei `npm run build` mitgebaut. Ist sie nicht gebaut, antwortet das Dashboard mit „Dashboard-UI ist nicht gebaut (npm run build:ui)“. Zum Deploy siehe [Update & Deploy](Update-and-Deploy).

## Anmelden

1. Öffne deine Dashboard-Adresse und klicke **Mit Discord anmelden**.
2. Discord fragt nach den Berechtigungen `identify` und `guilds` (dein Name/Avatar und deine Serverliste). Grumpy speichert keinen Discord-Token.
3. Nach der Anmeldung bleibst du bis zu **7 Tage** angemeldet – nutzt du das Dashboard **3 Tage** lang nicht, endet die Sitzung früher. Abmelden geht oben rechts über dein Konto-Menü → **Abmelden**; **Überall abmelden** beendet alle deine Sitzungen auf allen Geräten.

![Anmeldeseite des Grumpy-Dashboards mit „Mit Discord anmelden“](images/dashboard/login.webp)

*Beispieldaten: Anmeldeseite des Grumpy-Dashboards mit „Mit Discord anmelden“*

Anmelden kann sich nur, wer mindestens einen Server mit Grumpy teilt (bei gesetztem `dashboard.allowedGuildIds`: einen der erlaubten). Pro Person gibt es höchstens **5** gleichzeitige Sitzungen; eine sechste Anmeldung beendet die am längsten unbenutzte.

Meldungen beim Login:

| Meldung | Bedeutung |
|---|---|
| „Die Anmeldung wurde abgebrochen.“ | Du hast bei Discord auf „Abbrechen“ geklickt. |
| „Die Anmeldung ist abgelaufen oder ungültig. Bitte erneut versuchen.“ | Der Login-Vorgang war älter als 10 Minuten oder wurde in einem anderen Tab gestartet. |
| „Discord hat die Anmeldung abgelehnt. Bitte erneut versuchen.“ | Discord hat den Code nicht akzeptiert – meist falsches Client Secret oder Redirect nicht eingetragen. |
| „Du bist auf keinem Server, auf dem Grumpy läuft — hier gibt es für dich nichts zu verwalten.“ | Du teilst keinen (erlaubten) Server mit Grumpy. |

## Server auswählen

Unter **Server auswählen** siehst du alle Server, auf denen Grumpy ist **und** du Dashboard-Zugriff hast (bei gesetztem `dashboard.allowedGuildIds` nur diese Server). Der Server aus `guildId` in der `config.yml` trägt das Abzeichen **Hauptserver**.

![Server-Auswahl mit Hauptserver und weiterem Server](images/dashboard/server-auswahl.webp)

*Beispieldaten: Server-Auswahl mit Hauptserver und weiterem Server*

Oben in der Seitenleiste wechselst du jederzeit über **Server wechseln** zu einem anderen Server.

### Hauptserver und weitere Server

Grumpy ist ein selbst gehosteter Bot mit **einer** Konfiguration. Das hat Folgen:

| | Hauptserver | Weitere Server |
|---|---|---|
| Module an/aus, Modul-Einstellungen, Kanäle & Rollen | bearbeitbar | nicht sichtbar – gilt global für alle Server |
| Dashboard-Zugriff (Rollenregeln) | einstellbar und wirksam | Rollenregeln gelten hier nicht |
| Server-Backup | inkl. Bot-Einstellungen | nur Serverstruktur |
| Belohnungsrollen (Level & XP) | bearbeitbar | nur lesen |
| Eigene Radio-Sender | bearbeitbar (Server verwalten) | nur lesen – gelten global |
| Minecraft-Serverliste und starten/stoppen | Liste; Steuerung für Administratoren | nicht verfügbar |
| Tickets, Fälle, Inhalte, Mitglieder-Bereiche | ✔ | ✔ (Daten je Server getrennt) |

## Navigation

Die Seitenleiste zeigt nur, was du sehen darfst:

- **Dashboard** – die [Übersicht](Dashboard-Overview)
- **Module**, **Kanäle & Rollen** – nur auf dem Hauptserver ([Einstellungen](Dashboard-Settings))
- **Dashboard-Zugriff** – nur Hauptserver, nur Inhaber und Administratoren (siehe unten)
- **Server-Backup** – nur Inhaber und Administratoren ([Server-Backup](Dashboard-Backup))
- **Verwalten**: Tickets, Fallhistorie, Verlosungen, Minecraft
- **Inhalte & Automationen**: Inhalte erstellen, Selbst wählbare Rollen, Befehle & Trigger, Feeds, Server-Zähler
- **Mitglieder & Moderation**: Mitglieder ([Dashboard: Mitglieder](Dashboard-Member-Profiles)), Rollen ([Dashboard: Rollen](Dashboard-Roles)), Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio

![Übersicht auf dem Smartphone](images/dashboard/mobil-uebersicht.webp)

*Beispieldaten: Übersicht auf dem Smartphone*

![Aufgeklapptes Menü auf dem Smartphone](images/dashboard/mobil-menue.webp)

*Beispieldaten: Aufgeklapptes Menü auf dem Smartphone*

Ist ein Bereich für dich nur zum Lesen freigegeben, zeigt die Seite den Hinweis „Dieser Bereich ist für dich zum Lesen freigegeben. Änderungen erfordern Bearbeitungsrechte; für manche Aktionen sind zusätzlich Discord-Rechte nötig.“

Oben rechts siehst du, ob der Bot **Online** oder **Offline** ist. Im Konto-Menü dort findest du **Abmelden** und **Überall abmelden**.

## Dashboard-Zugriff (Bereichsrechte)

Wer das Dashboard öffnen darf, regelst du unter **Dashboard-Zugriff** (nur Hauptserver, nur Serverinhaber und Administratoren). Die Regeln werden in `config.yml` unter `dashboard.access` gespeichert und gelten sofort.

![Dashboard-Zugriff mit Bereichsrechten je Rolle](images/dashboard/dashboard-zugriff.webp)

*Beispieldaten: Dashboard-Zugriff mit Bereichsrechten je Rolle*

### Ohne Rollenregeln (Standard)

Solange **Rollenregeln aktivieren** aus ist, haben Serverinhaber, Administratoren und Mitglieder mit **Server verwalten** Vollzugriff auf alle Bereiche. Alle anderen sehen den Server nicht.

### Mit Rollenregeln

Schaltest du **Rollenregeln aktivieren** ein, haben nur noch zugewiesene Rollen Zugriff. Serverinhaber und Administratoren behalten immer Vollzugriff. „Server verwalten“ allein reicht dann **nicht** mehr.

So richtest du es ein:

1. **Rolle hinzufügen …** – eine Discord-Rolle auswählen (maximal 30 Rollen, jede nur einmal; von Integrationen verwaltete Rollen stehen nicht zur Wahl).
2. Für jeden Bereich **Kein Zugriff**, **Lesen** oder **Bearbeiten** wählen.
3. **Änderungen speichern**.

Hat jemand mehrere dieser Rollen, **addieren sich** die Rechte: Die höchste Stufe je Bereich gewinnt.

| Bereich (Label) | Schlüssel | Was dazugehört |
|---|---|---|
| Übersicht und Statistik | `overview` | Übersicht, Trends, Aktivität |
| Module und Einstellungen | `modules` | Module an/aus, Banner-Vorschau, Einstellungen der Module Sprachkanäle und Hilfe |
| Kanäle und Rollen | `core` | zentrale Kanäle und Rollen aus `config.yml` |
| Tickets | `tickets` | Ticket-Liste, Transkripte, Ticket-Aktionen, Ticket-Panels neu posten, Ticket-Einstellungen |
| Moderation und Fälle | `cases` | Fallhistorie, Moderationsaktionen |
| Verlosungen | `giveaways` | Verlosungen starten, beenden, neu auslosen |
| Minecraft-Status | `minecraft` | Minecraft-Seite (Einstellungen nur Administratoren) |
| Inhalte erstellen | `create` | Embed senden, Ankündigungen, Events, Umfragen, Einstellungen von Umfragen und News |
| Reaktionsrollen | `reactionroles` | Selbst wählbare Rollen und ihre Einstellungen |
| Befehle und Trigger | `commands` | Eigene Befehle, Text-Trigger |
| Feeds | `feeds` | RSS, YouTube, Twitch |
| Zähler | `counters` | Server-Zähler |
| Levelsystem | `leveling` | Level & XP, Rank-Karten-Vorschau, Level-Einstellungen |
| Temporäre Rollen | `temproles` | Rollen auf Zeit |
| Einladungen | `invites` | Einladungen und ihre Einstellungen |
| Starboard | `starboard` | Sternwand und ihre Einstellungen |
| Vorschläge | `suggestions` | Vorschläge und ihre Einstellungen |
| Geburtstage | `birthdays` | Geburtstage und ihre Einstellungen |
| Radio | `radio` | Radio, eigene Sender, Radio-Einstellungen |
| Rollen verwalten | `roles` | [Rollen](Dashboard-Roles) |
| Mitgliederprofile | `members` | [Mitglieder](Dashboard-Member-Profiles) (Profil-Abschnitte zusätzlich nach den übrigen Bereichen) |

**Lesen** erlaubt nur das Ansehen, **Bearbeiten** auch Änderungen.

Die **Einstellungen eines Moduls** gehören seit 2.1.1 zum Bereich dieses Moduls (siehe Spalte oben). Die Einstellungen von **Moderation**, **Willkommen** und **Minecraft** dürfen nur Serverinhaber und Administratoren ändern – egal welche Bereiche eine Rolle hat. Rollen, die hier Zugriff bekommen, zählen überall als Team-Rollen: Grumpy vergibt sie nie automatisch (Selbst wählbare Rollen, Belohnungen, Rollen-Befehle …), und nur Administratoren dürfen sie vergeben oder ihre Rechte ändern.

> **Discord-Rechte gelten zusätzlich.** Ein Bereichsrecht öffnet nur die Seite. Für die eigentliche Aktion prüft Grumpy deine Discord-Rechte wie beim Slash-Befehl – z. B. „Rollen verwalten“ für Rollen auf Zeit, „Mitglieder moderieren“ zum Aufheben einer Verwarnung, „Nachrichten verwalten“ für Umfragen. Details stehen auf den jeweiligen Seiten und im [Rechtemodell](Permissions).

Beispiel: Deine Rolle „Support“ bekommt **Tickets: Bearbeiten** und **Übersicht und Statistik: Lesen**. Supporter sehen dann nur die Übersicht und die Tickets – und dort nur Tickets, deren Kanal sie in Discord sehen dürfen.

## Versionsanzeige

Unten links in der Seitenleiste steht die laufende Version, z. B. `Grumpy v2.2.1 · 937016a`. Die Zahl kommt aus `package.json`, der Kurz-Commit aus der Datei `BUILD_COMMIT` (beim Deploy geschrieben, siehe [Update & Deploy](Update-and-Deploy)). Fährst du mit der Maus darüber, siehst du das Build-Datum. Fehlt der Commit, wurde `BUILD_COMMIT` beim Deploy nicht geschrieben.

## Was bewusst nicht im Dashboard ist

- **Persönliche Befehle**: Erinnerungen (`/remind`), der eigene Sprachkanal (`/voice …`), `/help`, `/rank` – die sind für Mitglieder in Discord gedacht.
- **Radio starten**: Ein Radio startest du mit `/radio start` aus einem Sprachkanal. Im Dashboard kannst du laufendes Radio umschalten, das Dauerradio steuern und eigene Sender pflegen.
- **Feed jetzt prüfen**: gibt es nur als Befehl.
- **News**: läuft als DM-Dialog mit dem Bot, siehe [News](GrumpyNews). Die News-Einstellungen findest du aber unter Module.
- **Server-Konsole** (`stop`, `help`): nur in der Pelican-Konsole bzw. im Terminal.

## Sicherheit in Kürze

- Anmeldung nur über Discord OAuth2 und nur mit einem gemeinsamen Server; Sitzung in einem signierten `httpOnly`-Cookie (`__Host-`-Präfix bei HTTPS), 3 Tage Leerlauf-Grenze, höchstens 5 Sitzungen pro Person, „Überall abmelden“.
- Deine Rechte werden bei **jeder** Anfrage neu gegen Discord geprüft – entziehst du jemandem eine Rolle, wirkt das sofort.
- Änderungen sind gegen Cross-Site-Anfragen geschützt, Login und API haben Rate-Limits.
- Rollen, die Grumpy vergibt oder anpingt, prüft das Dashboard beim Speichern gegen **deine** Rechte – und Grumpy vor jeder Vergabe noch einmal.
- Jede Änderung wird protokolliert ([Audit-Log](Dashboard-Audit-Log)).

Mehr dazu: [Schutzfunktionen](Security).

## Neu in 2.1.1 bis 2.2.1

- **Rollen-Verwaltung** – [Dashboard: Rollen](Dashboard-Roles)
- **Mitgliederprofile** und Namen statt IDs in allen Listen – [Dashboard: Mitglieder](Dashboard-Member-Profiles)
- **Eigene Radio-Sender** mit Stream-Test; Senderwechsel prüft den neuen Sender vorher – [Mitglieder & Moderation](Dashboard-Members#eigene-sender)
- **Ticket-Panels neu posten** funktioniert – [Mitglieder & Moderation](Dashboard-Members#ticket-panels-neu-posten)
- **Überarbeitete Hilfetexte** mit korrekten Platzhaltern im Einstellungs-Editor
- **Sicherheits-Update** (Rechte pro Modul, Rollenvergabe-Prüfung, Sitzungen) – [Schutzfunktionen](Security)

Alle Details: [Changelog](Changelog).

## Siehe auch

- [Konfiguration](Configuration) – `dashboard:`-Block und Umgebungsvariablen
- [Rechtemodell](Permissions)
- [Fehlersuche](Troubleshooting)
