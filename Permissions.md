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
| `/cc` | Alle | `add`/`edit`/`delete`: Server verwalten |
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
4. Rollen mit **gefährlichen Rechten** darf nur einrichten, wer Administrator ist (oder der Inhaber).

**Gefährliche Rechte** sind: Administrator, Server verwalten, Rollen verwalten, Kanäle verwalten, Webhooks verwalten, Nachrichten verwalten, Mitglieder bannen, Mitglieder kicken, Mitglieder moderieren, @everyone/@here erwähnen.

[Sticky Roles](GrumpyWelcome) geben solche Rollen grundsätzlich nie zurück – auch nicht an frühere Admins.

## Rollen-Pings

Wenn du einstellst, dass Grumpy später eine Rolle anpingt (Ankündigungen, Feeds …), musst du diese Rolle selbst pingen dürfen: `@everyone`, `@here` und nicht erwähnbare Rollen verlangen das Recht „@everyone, @here und alle Rollen erwähnen“.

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
| Radio (`radio`) | Radio |

**Nur für Inhaber und Administratoren:** Dashboard-Zugriff und Server-Backup.

**Nur im Hauptserver:** Module (Schalter und Einstellungen), Kanäle & Rollen und Dashboard-Zugriff. Diese Einstellungen gelten global für den ganzen Bot.

### Discord-Rechte gelten zusätzlich

Ein Bereichsrecht öffnet nur die Seite. Die Aktion selbst prüft Grumpy mit deinen echten Discord-Rechten – genau wie beim Slash-Befehl. Beispiel: Mit „Bearbeiten“ auf Moderation und Fälle, aber ohne „Mitglieder bannen“, kannst du im Dashboard niemanden bannen.

Mehr dazu: [Dashboard – Einstieg & Zugriff](Dashboard).

## Grumpys eigene Rechte

Damit alles funktioniert, braucht Grumpy auf dem Server passende Rechte (u. a. Rollen verwalten, Kanäle verwalten, Mitglieder kicken/bannen/moderieren, Nachrichten verwalten, Audit-Log anzeigen, Verbinden/Sprechen für das Radio) und eine Rolle möglichst weit oben in der Rollenliste. Den Einladungslink beschreibt [Ersteinrichtung](First-Setup).

## Siehe auch

- [Schutzfunktionen](Security)
- [Moderation](GrumpyMod)
- [Dashboard](Dashboard)
