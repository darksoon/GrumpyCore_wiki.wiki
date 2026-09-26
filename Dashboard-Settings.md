# Dashboard: Einstellungen

> 🇬🇧 [English version](Dashboard-Settings-EN)

Hier geht es um die drei Seiten, mit denen du Grumpy selbst konfigurierst: **Module**, die Einstellungen je Modul und **Kanäle & Rollen**.

## Global vs. Hauptserver

Grumpy hat **eine** Konfiguration für alle Server (`configs/config.yml` und `configs/modules/*.yml`). Deshalb gilt:

- Module, Modul-Einstellungen sowie Kanäle & Rollen **gelten für alle Server**, auf denen Grumpy läuft.
- Ändern kannst du sie **nur, wenn der Hauptserver** (`guildId` aus der `config.yml`) ausgewählt ist. Auf anderen Servern tauchen diese Menüpunkte nicht auf.
- Im Editor erinnert dich der Hinweis „Diese Einstellungen gelten für alle Server, auf denen Grumpy läuft.“ daran.

Benötigte Bereiche: **Module und Einstellungen** (Module, Modul-Einstellungen) bzw. **Kanäle und Rollen**. Siehe [Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte).

## Module

Unter **Module** siehst du jedes Modul als Kachel mit Name, Kurzbeschreibung und Schalter.

- Oben: „x von y eingeschaltet“, Suche (**Module suchen …**) und Filter **Alle / Ein / Aus**.
- Der Schalter setzt `addons.<modul>` in `config.yml`.
- **Einstellungen** auf der Kachel öffnet den Editor – nur bei Modulen mit eigener YAML-Datei.

> **Wichtig:** Modul-Schalter wirken erst **nach einem Neustart des Bots**. Die Kachel zeigt danach „Gespeichert — wird nach einem Neustart des Bots wirksam.“ Das ist dasselbe Verhalten wie bei `/settings addon` ([Einstellungen per Befehl](GrumpySettings)).

Ein ausgeschaltetes Modul registriert keine Befehle und reagiert auf nichts. In den Dashboard-Bereichen „Inhalte & Automationen“ kannst du Einträge ausgeschalteter Module trotzdem ansehen und bearbeiten – sie wirken aber erst wieder, wenn das Modul an ist.

## Modul-Einstellungen (Editor)

Diese Module haben einen Einstellungs-Editor:

| Modul im Dashboard | Datei | Wiki |
|---|---|---|
| Willkommen | `welcome.yml` | [Willkommen & Verifizierung](GrumpyWelcome) |
| Moderation | `mod.yml` | [Moderation](GrumpyMod) |
| Tickets | `tickets.yml` | [Tickets](GrumpyTickets) |
| Sprachkanäle | `voice.yml` | [Sprachkanäle](GrumpyVoice) |
| Hilfe | `help.yml` | [Hilfe](GrumpyHelp) |
| Radio | `music.yml` | [Radio](GrumpyMusic) |
| Selbst wählbare Rollen | `reactionroles.yml` | [Selbst wählbare Rollen](GrumpyReactionRoles) |
| Level & XP | `leveling.yml` | [Level & XP](GrumpyLeveling) |
| Vorschläge | `suggestions.yml` | [Vorschläge](GrumpySuggestions) |
| Umfragen | `polls.yml` | [Umfragen](GrumpyPolls) |
| Sternwand | `starboard.yml` | [Sternwand](GrumpyStarboard) |
| Geburtstage | `birthdays.yml` | [Geburtstage](GrumpyBirthdays) |
| News | `news.yml` | [News](GrumpyNews) |
| Einladungen | `invites.yml` | [Einladungen](GrumpyInvites) |
| Minecraft | `minecraft.yml` | [Minecraft](GrumpyMinecraft) |

Alle anderen Module speichern ihre Daten in der Datenbank und werden über Befehle bzw. die Bereiche unter [Inhalte & Automationen](Dashboard-Content) und [Mitglieder & Moderation](Dashboard-Members) gepflegt.

### So funktioniert der Editor

- Die Formulare werden **automatisch aus denselben Schemas** erzeugt, mit denen der Bot die YAML-Dateien beim Laden prüft. Was das Dashboard akzeptiert, akzeptiert auch der Bot.
- Jedes Feld hat eine deutsche Beschriftung und einen Hilfetext. Die Beschriftungen findest du auch in den Einstellungstabellen der Modulseiten.
- **Kanal- und Rollenfelder** sind Auswahllisten mit Suche. Listen (z. B. Ticket-Kategorien, Eskalationsstufen) kannst du mit **Hinzufügen**, **Entfernen**, **Nach oben** und **Nach unten** bearbeiten.
- Farben haben einen Farbwähler, freie Strukturen ein JSON-Feld (mit Prüfung „Ungültiges JSON“).
- Hast du ungespeicherte Änderungen, erscheint unten die Leiste „Du hast ungespeicherte Änderungen.“ mit **Verwerfen** und **Speichern**.

### Live-Vorschau

| Wo | Vorschau |
|---|---|
| Embed-Gruppen (z. B. Begrüßungs-Embed, Ticket-Willkommen) | Discord-ähnliche Embed-Vorschau direkt im Browser |
| Banner-Gruppen (Willkommen/Abschied) | Vom Server gerendertes PNG-Banner mit den **noch nicht gespeicherten** Werten |
| Level & XP | „Vorschau Rank-Karte (mit deinen XP)“ mit der gewählten Akzentfarbe |

Ein Hintergrundbild für das Banner lädt die Vorschau nur von öffentlichen `http(s)`-Adressen. Sonst erscheint „Hintergrundbild ignoriert: nur öffentliche http(s)-Adressen werden geladen.“ Die Vorschauen sind auf 20 Aufrufe pro Minute begrenzt.

### Speichern und Validierung

- Beim Speichern prüft der Server alle Werte. Fehler werden am Feld markiert („Bitte die markierten Felder korrigieren.“), gespeichert wird dann nichts.
- Grumpy schreibt nur geänderte Werte in die YAML-Datei zurück. **Kommentare und Reihenfolge bleiben erhalten.** Der Schreibvorgang ist atomar (erst temporäre Datei, dann Umbenennen).
- Enthält die Datei gerade ungültige Werte (z. B. von Hand falsch bearbeitet), zeigt der Editor „Die Datei enthält derzeit ungültige Werte. Beim Speichern wird sie mit den hier gezeigten Werten neu geschrieben.“
- Neue **Belohnungsrollen** bei Level & XP werden nur gespeichert, wenn du die Rolle selbst vergeben dürftest (unter deiner höchsten Rolle, keine gefährlichen Rechte für Nicht-Admins).

### Geheime Werte

Felder, deren Name auf `apiKey`, `secret`, `token` oder `password` endet (z. B. `pelican.apiKey` bei Minecraft), werden **nie im Klartext** an den Browser geschickt. Du siehst „Gespeichert (verborgen)“ mit den Knöpfen **Ändern** und **Beibehalten**. Solange du nichts Neues eingibst, bleibt der gespeicherte Wert unverändert. Im Audit-Log erscheint nur „(geheim)“.

### Wann wirkt eine Änderung?

| Änderung | Wirkt |
|---|---|
| Modul-Einstellungen | **sofort** – der Bot liest die Datei beim nächsten Zugriff neu |
| Minecraft-Einstellungen | sofort, der Status-Dienst wird neu gestartet |
| Kanäle & Rollen | sofort |
| Dashboard-Zugriff | sofort |
| Modul an/aus | erst **nach einem Bot-Neustart** |

Bereits gepostete Panels (Verifizierung, Tickets, Hilfe) werden durch eine Einstellungsänderung nicht automatisch neu gepostet. Nutze dafür die Befehle des jeweiligen Moduls (z. B. `/welcome setup-verify`, `/tickets setup-panel`, `/help redeploy`).

## Kanäle & Rollen

Die Seite **Kanäle & Rollen** („Zentrale Kanäle und Rollen des Hauptservers.“) bearbeitet die Blöcke `channels:` und `roles:` der `config.yml`.

**Kanäle:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`. Bei `levelup` gibt es zusätzlich **DM (Direktnachricht)**.

**Rollen:**

| Label | Key | Zweck |
|---|---|---|
| Unverifiziert | `roles.unverified` | Rolle beim Beitritt bis zur Verifizierung |
| Mitglied (verifiziert) | `roles.member` | Rolle nach der Verifizierung |
| Alarm-Ping | `roles.alert-ping` | wird bei Anti-Nuke-Alarm gepingt |
| Support (Report-Buttons) | `roles.support` | darf auf `/report`-Meldungen reagieren (bis zu 25 Rollen) |

Die Bedeutung jedes Kanals steht in der [Konfiguration](Configuration).

## Häufige Probleme

**Menüpunkte „Module“ und „Kanäle & Rollen“ fehlen** – Du hast nicht den Hauptserver ausgewählt, oder dir fehlt der Bereich „Module und Einstellungen“ bzw. „Kanäle und Rollen“.

**Modul eingeschaltet, aber Befehle fehlen** – Nach dem Umschalten den Bot neu starten.

**Einstellung gespeichert, Panel sieht alt aus** – Panels werden nicht automatisch neu gepostet, siehe oben.

## Siehe auch

- [Konfiguration](Configuration)
- [Einstellungen per Befehl (`/settings`)](GrumpySettings)
- [Audit-Log](Dashboard-Audit-Log)
