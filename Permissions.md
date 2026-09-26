# Rechtemodell

> 🇬🇧 [English version](Permissions-EN)

Wer darf was mit Grumpy? Diese Seite erklärt die drei Ebenen: **Discord-Rechte** bei Slash-Befehlen, **Rollenhierarchie und Rollen-Sicherheit** bei allem, was Rollen vergibt oder Mitglieder trifft, und die **Bereichsrechte im Dashboard**. Die Details je Befehl stehen auf den Modulseiten.

## Slash-Befehle: zwei Prüfungen

1. **Discord-Freigabe (Standard):** Jeder Befehl bringt eine Standard-Berechtigung mit (z. B. „Server verwalten“). Wer sie nicht hat, sieht den Befehl gar nicht. Serveradmins können das unter **Servereinstellungen → Integrationen → Grumpy** pro Rolle oder Kanal ändern.
2. **Prüfung im Code:** Weil sich die Discord-Freigabe überschreiben lässt, prüft Grumpy bei sensiblen Befehlen und Unterbefehlen das nötige Recht bei jeder Ausführung selbst. Wer den Befehl sieht, darf ihn also nicht automatisch ausführen.

### Überblick

| Befehl | Discord-Freigabe | Zusätzlich im Code geprüft |
|---|---|---|
| `/mod` | Mitglieder moderieren | `kick`: Mitglieder kicken · `ban`/`tempban`/`softban`/`unban`: Mitglieder bannen · `clear`/`purge`: Nachrichten verwalten · `slowmode`/`nuke`: Kanäle verwalten · `reload`: Server verwalten |
| `/report` | Alle | – |
| `/welcome` | Server verwalten | alle außer `preview-*`: Server verwalten |
| `/settings` | Administrator | – |
| `/tickets` | Server verwalten | – |
| `/ticket` | Alle | Ticket-Ersteller bzw. Team-Rollen der Ticket-Kategorie (`staffRoleIds`) |
| `/announce`, `/embed`, `/event` | Server verwalten | Server verwalten |
| `/giveaway`, `/rss`, `/youtube`, `/twitch`, `/serverstats`, `/xp`, `/botstatus` | Server verwalten | – |
| `/reactionrole` | Rollen verwalten | Rollen-Sicherheit (siehe unten) |
| `/temprole` | Rollen verwalten | Rollen verwalten + Rollen-Sicherheit |
| `/cc` | Alle | `add`/`edit`/`delete`: Server verwalten; `role-toggle` anlegen zusätzlich Rollen verwalten |
| `/cmd` | Alle | je Befehl eingestellte Rollenbeschränkung |
| `/trigger` | Alle | `add`/`remove`: Server verwalten |
| `/help` | Alle | `redeploy`/`reload`: Server verwalten |
| `/birthday` | Alle | `reload`: Server verwalten |
| `/invites` | Alle | `bonus`/`reload`: Server verwalten |
| `/mc` | Alle | `setup …`: Server verwalten |
| `/radio` | Alle | `passive …`/`reload`: Server verwalten; fremde Wiedergabe stoppen/übernehmen nur im selben Sprachkanal oder mit Server verwalten |
| `/voice` | Alle | nur für den eigenen Kanal; `reload`: Server verwalten |
| `/poll` | Alle | `create`/`end`: Nachrichten verwalten |
| `/starboard` | Alle | `remove`: Nachrichten verwalten |
| `/suggestion` | Alle | `status`: Server verwalten oder Team-Rolle aus `suggestions.staffRoles` |
| `/remind`, `/rank`, `/leaderboard`, `/ping` | Alle | – |

Die vollständige Befehlsliste findest du in der [Befehlsübersicht](Command-Reference).

## Rollenhierarchie

Bei Mod-Aktionen gegen Mitglieder (Verwarnen, Timeout, Kick, Bann) gilt – im Befehl wie im Dashboard:

- Deine höchste Rolle muss **über** der höchsten Rolle des Ziels liegen. Der Serverinhaber ist davon ausgenommen.
- Grumpys höchste Rolle muss ebenfalls über dem Ziel liegen.
- Dich selbst, Bots und den Serverinhaber kannst du nicht bestrafen.
- Die automatische Eskalation nach einer manuellen Verwarnung geht nur bis zu der Strafe, die du selbst verhängen dürftest.

## Rollen-Sicherheit

Wenn Grumpy Rollen im Auftrag anderer vergibt – bei [Selbst wählbare Rollen](GrumpyReactionRoles), [Rollen auf Zeit](GrumpyTempRoles), Rollen-Befehlen aus [Eigene Befehle](GrumpyCommands) und den entsprechenden Dashboard-Bereichen – prüft Grumpy beim Einrichten:

1. Nie `@everyone` und nie von Integrationen verwaltete Rollen.
2. Grumpy braucht „Rollen verwalten“ und die Rolle muss **unter** Grumpys höchster Rolle liegen.
3. Die Rolle muss unter **deiner** höchsten Rolle liegen (Serverinhaber ausgenommen).
4. Rollen mit **gefährlichen Rechten** – oder mit Dashboard-Zugriff, siehe unten – darf nur einrichten, wer Administrator ist (oder der Inhaber).

Dieselbe Prüfung gilt beim Speichern für **alle Einstellungen, über die Grumpy Rollen automatisch vergibt**: `roles.unverified` und `roles.member` (Verifizierung), `roleId` (Geburtstage), `roleRewards[].roleId` (Level), `rewardRoles[].roleId` (Einladungen) und `staffRoleIds` (Ticket-Kategorien). Geprüft werden neu eingetragene Rollen; bereits vorhandene blockieren das Speichern nicht.

**Prüfung zur Laufzeit:** Weil sich Rollen nachträglich ändern können, prüft Grumpy vor **jeder** automatischen Vergabe erneut – bei Verifizierung, Geburtstag, Level- und Einladungs-Belohnung, dem Klick auf eine selbst wählbare Rolle und `role-toggle`-Befehlen. Nie vergeben werden dann: unbekannte Rollen, `@everyone`, verwaltete Rollen, Rollen über Grumpy sowie Rollen mit gefährlichen Rechten oder Dashboard-Zugriff.

**`role-toggle`** (Rolle an/aus per `/cmd`) darf nur anlegen, wer selbst „Rollen verwalten“ hat – danach kann jeder Nutzer des Befehls sich die Rolle geben.

**Gefährliche Rechte** sind: Administrator, Server verwalten, Rollen verwalten, Kanäle verwalten, Webhooks verwalten, Nachrichten verwalten, Mitglieder bannen, Mitglieder kicken, Mitglieder moderieren, @everyone/@here erwähnen.

**Dashboard-Rollen gelten als gefährlich.** Rollen, die unter **Dashboard-Zugriff** Bereiche bekommen, haben zwar keine Discord-Rechte, erlauben aber Änderungen am Bot. Grumpy behandelt sie deshalb überall wie Rollen mit gefährlichen Rechten: keine Selbst-Vergabe, keine Belohnung, keine Sticky-Rückgabe, vergeben und ändern nur durch Administratoren.

[Sticky Roles](GrumpyWelcome) geben solche Rollen grundsätzlich nie zurück – auch nicht an frühere Admins.

## Rollen-Pings

Wenn du einstellst, dass Grumpy später eine Rolle anpingt (Ankündigungen, Feeds …), musst du diese Rolle selbst pingen dürfen: `@everyone`, `@here` und nicht erwähnbare Rollen verlangen das Recht „@everyone, @here und alle Rollen erwähnen“. Das gilt für Ankündigungen, Feeds (RSS, YouTube, Twitch), die Ping-Rollen der Ticket-Kategorien (`pingRoleIds`) und `roles.alert-ping`. Bearbeitest du eine Ankündigung oder einen Feed, wird auch die bereits eingetragene Ping-Rolle gegen dich geprüft.

## Team-Rollen in `config.yml`

| Key | Wofür |
|---|---|
| `roles.support` | Rollen, die die Buttons an `/report`-Meldungen benutzen dürfen (zusätzlich zu „Mitglieder moderieren“). Für Timeout/Kick/Bann braucht der Klickende trotzdem das passende Discord-Recht. **Nicht** für Tickets. |
| `roles.alert-ping` | Wird beim Anti-Nuke-Alarm angepingt. |
| `roles.unverified`, `roles.member` | Rollen der [Verifizierung](GrumpyWelcome). |

Ticket-Zugriff regelst du pro Kategorie über `staffRoleIds` (siehe [Tickets](GrumpyTickets)).

## Dashboard-Zugriff

### Wer kommt rein?

Das Dashboard prüft deine Rechte bei **jeder** Anfrage neu gegen Discord – eine entzogene Rolle wirkt sofort, ohne neues Login.

| Modus | Wer hat Zugriff |
|---|---|
| **Rollenregeln aus** (Standard) | Serverinhaber, Administratoren und Mitglieder mit „Server verwalten“ – jeweils Vollzugriff. |
| **Rollenregeln an** (nur Hauptserver) | Serverinhaber und Administratoren behalten Vollzugriff. Alle anderen nur über zugewiesene Rollen, und nur für die freigegebenen Bereiche. „Server verwalten“ allein reicht dann nicht mehr. |

Die Rollenregeln stellst du unter **Dashboard-Zugriff** ein (nur im Hauptserver und nur für Inhaber/Administratoren sichtbar). Gespeichert werden sie in `config.yml` unter `dashboard.access` (höchstens 30 Rollen). Auf anderen Servern, auf denen Grumpy ist, gilt immer der Modus „Rollenregeln aus“.

### Bereiche und Stufen

Jede Rolle bekommt pro Bereich **Kein Zugriff**, **Lesen** oder **Bearbeiten**. Hat jemand mehrere Rollen, gilt jeweils die höchste Stufe.

| Bereich (Key) | Im Dashboard |
|---|---|
| Übersicht und Statistik (`overview`) | Dashboard-Startseite, Trends |
| Module und Einstellungen (`modules`) | Module (Schalter) und Einstellungs-Editor |
| Kanäle und Rollen (`core`) | Kanäle & Rollen |
| Tickets (`tickets`) | Verwalten → Tickets |
| Moderation und Fälle (`cases`) | Verwalten → Fallhistorie, Mod-Aktionen |
| Verlosungen (`giveaways`) | Verwalten → Verlosungen |
| Minecraft-Status (`minecraft`) | Verwalten → Minecraft |
| Inhalte erstellen (`create`) | Embeds, Ankündigungen, Events, Umfragen |
| Reaktionsrollen (`reactionroles`) | Selbst wählbare Rollen |
| Befehle und Trigger (`commands`) | Eigene Befehle, Trigger |
| Feeds (`feeds`) | RSS, YouTube, Twitch |
| Zähler (`counters`) | Server-Zähler |
| Levelsystem (`leveling`) | Level & XP |
| Temporäre Rollen (`temproles`) | Rollen auf Zeit |
| Einladungen (`invites`) | Einladungen |
| Starboard (`starboard`) | Sternwand |
| Vorschläge (`suggestions`) | Vorschläge |
| Geburtstage (`birthdays`) | Geburtstage |
| Radio (`radio`) | Radio, eigene Sender |
| Rollen verwalten (`roles`) | [Rollen](Dashboard-Roles) |
| Mitgliederprofile (`members`) | [Mitglieder](Dashboard-Member-Profiles) |

**Nur für Inhaber und Administratoren:** Dashboard-Zugriff und Server-Backup.

**Nur im Hauptserver:** Module (Schalter und Einstellungen), Kanäle & Rollen, Dashboard-Zugriff und eigene Radio-Sender. Diese Einstellungen gelten global für den ganzen Bot.

**Modul-Einstellungen pro Bereich:** Die Einstellungen eines Moduls gehören seit 2.1.1 zu dessen Bereich – Tickets zu „Tickets“, Level & XP zu „Levelsystem“, Radio zu „Radio“, Umfragen und News zu „Inhalte erstellen“ usw. (Tabelle in [Dashboard: Einstellungen](Dashboard-Settings)). Sprachkanäle und Hilfe hängen an „Module und Einstellungen“. **Moderation, Willkommen und Minecraft** ändern nur Inhaber und Administratoren – dort geht es um AutoMod/Anti-Nuke, Verifizierung und den Pelican-Zugang.

### Rollen verwalten im Dashboard

Auf der Seite [Rollen](Dashboard-Roles) gelten die Discord-Regeln, geprüft mit deinen echten Rechten:

- Du brauchst „Rollen verwalten“ (Inhaber/Administrator implizit), Grumpy ebenfalls.
- Betroffene Rolle **und** neue Position liegen unter deiner höchsten Rolle (Inhaber ausgenommen) **und** unter Grumpys höchster Rolle.
- Du kannst einer Rolle nur Rechte geben, die du selbst hast. Gefährliche Rechte gibt nur ein Administrator – auch wer sie einzeln hat, darf sie nicht weitergeben.
- Rollen mit gefährlichen Rechten oder Dashboard-Zugriff vergeben und deren Rechte ändern nur Administratoren.
- Verwaltete Rollen (Bots, Integrationen, Booster) sind schreibgeschützt; bei `@everyone` lassen sich nur die Rechte ändern.

### Weitere Grenzen im Dashboard

- **Keine Selbstbegünstigung:** XP geben/setzen und positive Bonus-Einladungen gehen nicht aufs eigene Konto (außer als Inhaber).
- **Zähler** benennen Kanäle um und verlangen deshalb „Kanäle verwalten“.
- **Ticket-Aktionen** (schließen, Mitglieder hinzufügen/entfernen) nur bei Tickets, deren Kanal oder Transkript du sehen darfst.
- **Backup-Import** ändert keine Rollen auf oder über deiner höchsten Rolle und verschiebt keine dorthin (Inhaber ausgenommen).
- **Mitgliederprofile** zeigen jeden Abschnitt (Fälle, Tickets, Level …) nur, wenn du den zugehörigen Bereich lesen darfst.
- **Übersicht:** Aktivitäten erscheinen nur aus Bereichen, die du lesen darfst; Dashboard-Änderungen sehen nur Administratoren.

### Discord-Rechte gelten zusätzlich

Ein Bereichsrecht öffnet nur die Seite. Die Aktion selbst prüft Grumpy mit deinen echten Discord-Rechten – genau wie beim Slash-Befehl. Beispiel: Mit „Bearbeiten“ auf Moderation und Fälle, aber ohne „Mitglieder bannen“, kannst du im Dashboard niemanden bannen.

Mehr dazu: [Dashboard – Einstieg & Zugriff](Dashboard).

## Grumpys eigene Rechte

Damit alles funktioniert, braucht Grumpy auf dem Server passende Rechte (u. a. Rollen verwalten, Kanäle verwalten, Mitglieder kicken/bannen/moderieren, Nachrichten verwalten, Audit-Log anzeigen, Verbinden/Sprechen für das Radio) und eine Rolle möglichst weit oben in der Rollenliste. Den Einladungslink beschreibt [Ersteinrichtung](First-Setup).

## Siehe auch

- [Schutzfunktionen](Security)
- [Moderation](GrumpyMod)
- [Dashboard](Dashboard)
