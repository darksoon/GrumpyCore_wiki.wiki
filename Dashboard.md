# Web-Dashboard

> 🇬🇧 [English version](Dashboard-EN)

Das Grumpy-Dashboard ist eine Browser-Oberfläche für deinen Bot. Du meldest dich mit deinem Discord-Konto an und verwaltest dort fast alles, was Grumpy kann: Module an- und ausschalten, Einstellungen bearbeiten, Tickets und Fälle ansehen, Inhalte posten, Level, Verlosungen, Minecraft-Server und mehr.

Slash-Befehle und Dashboard nutzen dieselbe Logik. Was du im Dashboard tust, prüft Grumpy mit denselben Regeln wie beim Befehl – inklusive deiner echten Discord-Rechte.

## Inhalt dieses Kapitels

| Seite | Worum es geht |
|---|---|
| [Übersicht & Trends](Dashboard-Overview) | Startseite eines Servers: Kennzahlen, Entwicklung, letzte Aktivität |
| [Einstellungen](Dashboard-Settings) | Module an/aus, Modul-Einstellungen, Kanäle & Rollen – global über den Hauptserver |
| [Inhalte & Automationen](Dashboard-Content) | Embeds, Ankündigungen, Events, Umfragen, Selbst wählbare Rollen, Befehle & Trigger, Feeds, Server-Zähler |
| [Mitglieder & Moderation](Dashboard-Members) | Tickets, Fallhistorie, Verlosungen, Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio |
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
3. Nach der Anmeldung bleibst du **7 Tage** angemeldet. Abmelden geht oben rechts über dein Konto-Menü → **Abmelden**.

Meldungen beim Login:

| Meldung | Bedeutung |
|---|---|
| „Die Anmeldung wurde abgebrochen.“ | Du hast bei Discord auf „Abbrechen“ geklickt. |
| „Die Anmeldung ist abgelaufen oder ungültig. Bitte erneut versuchen.“ | Der Login-Vorgang war älter als 10 Minuten oder wurde in einem anderen Tab gestartet. |
| „Discord hat die Anmeldung abgelehnt. Bitte erneut versuchen.“ | Discord hat den Code nicht akzeptiert – meist falsches Client Secret oder Redirect nicht eingetragen. |

## Server auswählen

Unter **Server auswählen** siehst du alle Server, auf denen Grumpy ist **und** du Dashboard-Zugriff hast. Der Server aus `guildId` in der `config.yml` trägt das Abzeichen **Hauptserver**.

Oben in der Seitenleiste wechselst du jederzeit über **Server wechseln** zu einem anderen Server.

### Hauptserver und weitere Server

Grumpy ist ein selbst gehosteter Bot mit **einer** Konfiguration. Das hat Folgen:

| | Hauptserver | Weitere Server |
|---|---|---|
| Module an/aus, Modul-Einstellungen, Kanäle & Rollen | bearbeitbar | nicht sichtbar – gilt global für alle Server |
| Dashboard-Zugriff (Rollenregeln) | einstellbar und wirksam | Rollenregeln gelten hier nicht |
| Server-Backup | inkl. Bot-Einstellungen | nur Serverstruktur |
| Belohnungsrollen (Level & XP) | bearbeitbar | nur lesen |
| Minecraft starten/stoppen | Administratoren | nicht möglich |
| Tickets, Fälle, Inhalte, Mitglieder-Bereiche | ✔ | ✔ (Daten je Server getrennt) |

## Navigation

Die Seitenleiste zeigt nur, was du sehen darfst:

- **Dashboard** – die [Übersicht](Dashboard-Overview)
- **Module**, **Kanäle & Rollen** – nur auf dem Hauptserver ([Einstellungen](Dashboard-Settings))
- **Dashboard-Zugriff** – nur Hauptserver, nur Inhaber und Administratoren (siehe unten)
- **Server-Backup** – nur Inhaber und Administratoren ([Server-Backup](Dashboard-Backup))
- **Verwalten**: Tickets, Fallhistorie, Verlosungen, Minecraft
- **Inhalte & Automationen**: Inhalte erstellen, Selbst wählbare Rollen, Befehle & Trigger, Feeds, Server-Zähler
- **Mitglieder & Moderation**: Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio

Ist ein Bereich für dich nur zum Lesen freigegeben, zeigt die Seite den Hinweis „Dieser Bereich ist für dich zum Lesen freigegeben. Änderungen erfordern Bearbeitungsrechte; für manche Aktionen sind zusätzlich Discord-Rechte nötig.“

Oben rechts siehst du, ob der Bot **Online** oder **Offline** ist.

## Dashboard-Zugriff (Bereichsrechte)

Wer das Dashboard öffnen darf, regelst du unter **Dashboard-Zugriff** (nur Hauptserver, nur Serverinhaber und Administratoren). Die Regeln werden in `config.yml` unter `dashboard.access` gespeichert und gelten sofort.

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
| Module und Einstellungen | `modules` | Module an/aus, Modul-Einstellungen, Banner-Vorschau |
| Kanäle und Rollen | `core` | zentrale Kanäle und Rollen aus `config.yml` |
| Tickets | `tickets` | Ticket-Liste, Transkripte, Ticket-Aktionen |
| Moderation und Fälle | `cases` | Fallhistorie, Moderationsaktionen |
| Verlosungen | `giveaways` | Verlosungen starten, beenden, neu auslosen |
| Minecraft-Status | `minecraft` | Minecraft-Seite |
| Inhalte erstellen | `create` | Embed senden, Ankündigungen, Events, Umfragen |
| Reaktionsrollen | `reactionroles` | Selbst wählbare Rollen |
| Befehle und Trigger | `commands` | Eigene Befehle, Text-Trigger |
| Feeds | `feeds` | RSS, YouTube, Twitch |
| Zähler | `counters` | Server-Zähler |
| Levelsystem | `leveling` | Level & XP, Rank-Karten-Vorschau |
| Temporäre Rollen | `temproles` | Rollen auf Zeit |
| Einladungen | `invites` | Einladungen |
| Starboard | `starboard` | Sternwand |
| Vorschläge | `suggestions` | Vorschläge |
| Geburtstage | `birthdays` | Geburtstage |
| Radio | `radio` | Radio |

**Lesen** erlaubt nur das Ansehen, **Bearbeiten** auch Änderungen.

> **Discord-Rechte gelten zusätzlich.** Ein Bereichsrecht öffnet nur die Seite. Für die eigentliche Aktion prüft Grumpy deine Discord-Rechte wie beim Slash-Befehl – z. B. „Rollen verwalten“ für Rollen auf Zeit, „Mitglieder moderieren“ zum Aufheben einer Verwarnung, „Nachrichten verwalten“ für Umfragen. Details stehen auf den jeweiligen Seiten und im [Rechtemodell](Permissions).

Beispiel: Deine Rolle „Support“ bekommt **Tickets: Bearbeiten** und **Übersicht und Statistik: Lesen**. Supporter sehen dann nur die Übersicht und die Tickets – und dort nur Tickets, deren Kanal sie in Discord sehen dürfen.

## Versionsanzeige

Unten links in der Seitenleiste steht die laufende Version, z. B. `Grumpy v2.1.0 · 9c2d7e8`. Die Zahl kommt aus `package.json`, der Kurz-Commit aus der Datei `BUILD_COMMIT` (beim Deploy geschrieben, siehe [Update & Deploy](Update-and-Deploy)). Fährst du mit der Maus darüber, siehst du das Build-Datum. Fehlt der Commit, wurde `BUILD_COMMIT` beim Deploy nicht geschrieben.

## Was bewusst nicht im Dashboard ist

- **Persönliche Befehle**: Erinnerungen (`/remind`), der eigene Sprachkanal (`/voice …`), `/help`, `/rank` – die sind für Mitglieder in Discord gedacht.
- **Radio starten**: Ein Radio startest du mit `/radio start` aus einem Sprachkanal. Im Dashboard kannst du laufendes Radio umschalten und das Dauerradio steuern.
- **Feed jetzt prüfen**: gibt es nur als Befehl.
- **News**: läuft als DM-Dialog mit dem Bot, siehe [News](GrumpyNews). Die News-Einstellungen findest du aber unter Module.
- **Ticket-Panels posten**: per `/tickets setup-panel`, siehe [Tickets](GrumpyTickets).
- **Server-Konsole** (`stop`, `help`): nur in der Pelican-Konsole bzw. im Terminal.

## Sicherheit in Kürze

- Anmeldung nur über Discord OAuth2, Sitzung in einem signierten, `httpOnly`-Cookie.
- Deine Rechte werden bei **jeder** Anfrage neu gegen Discord geprüft – entziehst du jemandem eine Rolle, wirkt das sofort.
- Änderungen sind gegen Cross-Site-Anfragen geschützt, Login und API haben Rate-Limits.
- Jede Änderung wird protokolliert ([Audit-Log](Dashboard-Audit-Log)).

Mehr dazu: [Schutzfunktionen](Security).

## Demnächst (kommt mit v2.1.1/2.2)

> ⚠️ **Platzhalter – wird nach dem Release ergänzt.**

- Rollen-Verwaltung
- Mitgliederprofile
- Eigene Radio-Sender
- Überarbeitete Texte

## Siehe auch

- [Konfiguration](Configuration) – `dashboard:`-Block und Umgebungsvariablen
- [Rechtemodell](Permissions)
- [Fehlersuche](Troubleshooting)
