# Dashboard: Einstellungen

> 🇬🇧 [English version](Dashboard-Settings-EN)

Hier geht es um die drei Seiten, mit denen du Grumpy selbst konfigurierst: **Module**, die Einstellungen je Modul und **Kanäle & Rollen**.

## Global vs. Hauptserver

Grumpy hat **eine** Konfiguration für alle Server (`configs/config.yml` und `configs/modules/*.yml`). Deshalb gilt:

- Module, Modul-Einstellungen sowie Kanäle & Rollen **gelten für alle Server**, auf denen Grumpy läuft.
- Ändern kannst du sie **nur, wenn der Hauptserver** (`guildId` aus der `config.yml`) ausgewählt ist. Auf anderen Servern tauchen diese Menüpunkte nicht auf.
- Im Editor erinnert dich der Hinweis „Diese Einstellungen gelten für alle Server, auf denen Grumpy läuft.“ daran.

Benötigte Bereiche: **Module und Einstellungen** für die Modul-Schalter, **Kanäle und Rollen** für Kanäle & Rollen. Die Einstellungen eines Moduls hängen seit 2.1.1 am **Bereich des jeweiligen Moduls** (Tabelle unten) – wer z. B. „Tickets: Bearbeiten“ hat, kann die Ticket-Einstellungen ändern, aber nicht die Level-Einstellungen. Die sicherheitskritischen Module **Moderation** (AutoMod/Anti-Nuke), **Willkommen** (Verifizierung) und **Minecraft** (Pelican) dürfen nur Serverinhaber und Administratoren ändern. Siehe [Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte).

## Module

Unter **Module** siehst du jedes Modul als Kachel mit Name, Kurzbeschreibung und Schalter.

![Modul-Kacheln mit Schaltern und Links zu den Einstellungen](images/dashboard/module.webp)

*Beispieldaten: Modul-Kacheln mit Schaltern und Links zu den Einstellungen*

- Oben: „x von y eingeschaltet“, Suche (**Module suchen …**) und Filter **Alle / Ein / Aus**.
- Der Schalter setzt `addons.<modul>` in `config.yml`.
- **Einstellungen** auf der Kachel öffnet den Editor – nur bei Modulen mit eigener YAML-Datei.

> **Wichtig:** Modul-Schalter wirken erst **nach einem Neustart des Bots**. Die Kachel zeigt danach „Gespeichert — wird nach einem Neustart des Bots wirksam.“ Das ist dasselbe Verhalten wie bei `/settings addon` ([Einstellungen per Befehl](GrumpySettings)).

Ein ausgeschaltetes Modul registriert keine Befehle und reagiert auf nichts. In den Dashboard-Bereichen „Inhalte & Automationen“ kannst du Einträge ausgeschalteter Module trotzdem ansehen und bearbeiten – sie wirken aber erst wieder, wenn das Modul an ist.

## Modul-Einstellungen (Editor)

Diese Module haben einen Einstellungs-Editor:

| Modul im Dashboard | Datei | Bereich (Bearbeiten nötig) | Wiki |
|---|---|---|---|
| Willkommen | `welcome.yml` | nur Administratoren | [Willkommen & Verifizierung](GrumpyWelcome) |
| Moderation | `mod.yml` | nur Administratoren | [Moderation](GrumpyMod) |
| Tickets | `tickets.yml` | Tickets | [Tickets](GrumpyTickets) |
| Sprachkanäle | `voice.yml` | Module und Einstellungen | [Sprachkanäle](GrumpyVoice) |
| Hilfe | `help.yml` | Module und Einstellungen | [Hilfe](GrumpyHelp) |
| Radio | `music.yml` | Radio | [Radio](GrumpyMusic) |
| Selbst wählbare Rollen | `reactionroles.yml` | Reaktionsrollen | [Selbst wählbare Rollen](GrumpyReactionRoles) |
| Level & XP | `leveling.yml` | Levelsystem | [Level & XP](GrumpyLeveling) |
| Vorschläge | `suggestions.yml` | Vorschläge | [Vorschläge](GrumpySuggestions) |
| Umfragen | `polls.yml` | Inhalte erstellen | [Umfragen](GrumpyPolls) |
| Sternwand | `starboard.yml` | Starboard | [Sternwand](GrumpyStarboard) |
| Geburtstage | `birthdays.yml` | Geburtstage | [Geburtstage](GrumpyBirthdays) |
| News | `news.yml` | Inhalte erstellen | [News](GrumpyNews) |
| Einladungen | `invites.yml` | Einladungen | [Einladungen](GrumpyInvites) |
| Minecraft | `minecraft.yml` | nur Administratoren | [Minecraft](GrumpyMinecraft) |

![Einstellungs-Editor „Level & XP“ mit Rang-Karten-Vorschau und Hilfetexten](images/dashboard/einstellungen-leveling.webp)

*Beispieldaten: Einstellungs-Editor „Level & XP“ mit Rang-Karten-Vorschau und Hilfetexten*

Alle anderen Module speichern ihre Daten in der Datenbank und werden über Befehle bzw. die Bereiche unter [Inhalte & Automationen](Dashboard-Content) und [Mitglieder & Moderation](Dashboard-Members) gepflegt.

### So funktioniert der Editor

- Die Formulare werden **automatisch aus denselben Schemas** erzeugt, mit denen der Bot die YAML-Dateien beim Laden prüft. Was das Dashboard akzeptiert, akzeptiert auch der Bot.
- Jedes Feld hat eine deutsche Beschriftung und einen Hilfetext. Die Beschriftungen findest du auch in den Einstellungstabellen der Modulseiten.
- **Kanal- und Rollenfelder** sind Auswahllisten mit Suche. Listen (z. B. Ticket-Kategorien, Eskalationsstufen) kannst du mit **Hinzufügen**, **Entfernen**, **Nach oben** und **Nach unten** bearbeiten.
- Farben haben einen Farbwähler, freie Strukturen ein JSON-Feld (mit Prüfung „Ungültiges JSON“).
- Hast du ungespeicherte Änderungen, erscheint unten die Leiste „Du hast ungespeicherte Änderungen.“ mit **Verwerfen** und **Speichern**.

![Einstellungs-Editor „Willkommen“ mit aufklappbaren Gruppen](images/dashboard/einstellungen-welcome.webp)

*Beispieldaten: Einstellungs-Editor „Willkommen“ mit aufklappbaren Gruppen*

### Live-Vorschau

| Wo | Vorschau |
|---|---|
| Embed-Gruppen (z. B. Begrüßungs-Embed, Ticket-Willkommen) | Discord-ähnliche Embed-Vorschau direkt im Browser |
| Banner-Gruppen (Willkommen/Abschied) | Vom Server gerendertes PNG-Banner mit den **noch nicht gespeicherten** Werten |
| Level & XP | „Vorschau Rank-Karte (mit deinen XP)“ mit der gewählten Akzentfarbe |

![Embed-Gruppe der Begrüßung mit Live-Vorschau](images/dashboard/einstellungen-welcome-embed.webp)

*Beispieldaten: Embed-Gruppe der Begrüßung mit Live-Vorschau*

![Banner-Gruppe der Begrüßung mit serverseitig gerenderter Vorschau](images/dashboard/einstellungen-welcome-banner.webp)

*Beispieldaten: Banner-Gruppe der Begrüßung mit serverseitig gerenderter Vorschau*

Ein Hintergrundbild für das Banner lädt die Vorschau nur von öffentlichen `http(s)`-Adressen. Sonst erscheint „Hintergrundbild ignoriert: nur öffentliche http(s)-Adressen werden geladen.“ Die Vorschauen sind auf 20 Aufrufe pro Minute begrenzt.

### Speichern und Validierung

- Beim Speichern prüft der Server alle Werte. Fehler werden am Feld markiert („Bitte die markierten Felder korrigieren.“), gespeichert wird dann nichts.
- Grumpy schreibt nur geänderte Werte in die YAML-Datei zurück. **Kommentare und Reihenfolge bleiben erhalten.** Der Schreibvorgang ist atomar (erst temporäre Datei, dann Umbenennen).
- Enthält die Datei gerade ungültige Werte (z. B. von Hand falsch bearbeitet), zeigt der Editor „Die Datei enthält derzeit ungültige Werte. Beim Speichern wird sie mit den hier gezeigten Werten neu geschrieben.“
- **Rollen, die Grumpy später vergibt**, prüft der Server beim Speichern wie eine direkte Vergabe durch dich: Belohnungsrollen bei Level & XP (`roleRewards[].roleId`) und Einladungen (`rewardRoles[].roleId`), die Geburtstagsrolle (`roleId`) und die Team-Rollen der Ticket-Kategorien (`staffRoleIds`). Eine **neu eingetragene** Rolle muss unter deiner höchsten Rolle liegen und darf keine Team-Rechte haben und keinen Dashboard-Zugriff geben (außer du bist Administrator). Sonst: „Rolle nicht vergebbar (…)“. Bereits eingetragene Rollen blockieren das Speichern nicht; zur Laufzeit prüft Grumpy ohnehin vor jeder Vergabe erneut.
- **Ping-Rollen** der Ticket-Kategorien (`pingRoleIds`): eine neue, nicht erwähnbare Rolle (oder @everyone) nur mit „@everyone erwähnen“, sonst „Rolle nicht pingbar (…)“.
- **Radio-Sender** (`presets[].url`): neue oder geänderte Stream-URLs müssen `http(s)` sein, dürfen keine Zugangsdaten enthalten und müssen auf öffentliche Adressen zeigen – dieselbe Prüfung wie auf der [Radio-Seite](Dashboard-Members#eigene-sender).
- **Minecraft:** `pelican.url` nur `https://`; den Block `pelican` ändern nur Administratoren.

### Geheime Werte

Felder, deren Name auf `apiKey`, `secret`, `token` oder `password` endet (z. B. `pelican.apiKey` bei Minecraft), werden **nie im Klartext** an den Browser geschickt. Du siehst „Gespeichert (verborgen)“ mit den Knöpfen **Ändern** und **Beibehalten**. Solange du nichts Neues eingibst, bleibt der gespeicherte Wert unverändert. Im Audit-Log erscheint nur „(geheim)“.

Manche Geheimnisse sind an ein anderes Feld gebunden: Der Pelican-Schlüssel gehört zu `pelican.url`. Änderst du die Adresse, musst du den Schlüssel neu eingeben („Nach Änderung von pelican.url muss der Schlüssel neu eingegeben werden“) – so wandert ein gespeicherter Schlüssel nie zu einer anderen Adresse.

### Wann wirkt eine Änderung?

| Änderung | Wirkt |
|---|---|
| Modul-Einstellungen | **sofort** – der Bot liest die Datei beim nächsten Zugriff neu |
| Minecraft-Einstellungen | sofort, der Status-Dienst wird neu gestartet |
| Kanäle & Rollen | sofort |
| Dashboard-Zugriff | sofort |
| Modul an/aus | erst **nach einem Bot-Neustart** |

Bereits gepostete Panels (Verifizierung, Tickets, Hilfe) werden durch eine Einstellungsänderung nicht automatisch neu gepostet. Nutze dafür die Befehle des jeweiligen Moduls (z. B. `/welcome setup-verify`, `/tickets setup-panel`, `/help redeploy`) – Ticket-Panels kannst du auch direkt im Dashboard unter **Verwalten → Tickets → Ticket-Panels → Neu posten** neu posten ([Dashboard: Mitglieder & Moderation](Dashboard-Members#ticket-panels-neu-posten)).

## Kanäle & Rollen

Die Seite **Kanäle & Rollen** („Die Grundeinstellungen, auf die mehrere Module zurückgreifen: z. B. Log-, Willkommens- und Radio-Kanal sowie Team- und Verifizierungsrollen. Gilt für den ganzen Bot.“) bearbeitet die Blöcke `channels:` und `roles:` der `config.yml`.

![Seite „Kanäle & Rollen“ mit Kanal- und Rollenzuordnungen](images/dashboard/kanaele-rollen.webp)

*Beispieldaten: Seite „Kanäle & Rollen“ mit Kanal- und Rollenzuordnungen*

**Kanäle:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`. Bei `levelup` gibt es zusätzlich **DM (Direktnachricht)**.

**Rollen:**

| Label | Key | Zweck |
|---|---|---|
| Unverifiziert | `roles.unverified` | Rolle beim Beitritt bis zur Verifizierung |
| Mitglied (verifiziert) | `roles.member` | Rolle nach der Verifizierung |
| Alarm-Ping | `roles.alert-ping` | wird bei Anti-Nuke-Alarm gepingt |
| Support (Report-Buttons) | `roles.support` | darf auf `/report`-Meldungen reagieren (bis zu 25 Rollen) |

Beim Speichern prüft Grumpy:

- Kanäle und Rollen müssen zu diesem Server gehören („Kanal gehört nicht zu diesem Server“ bzw. „Rolle gehört nicht zu diesem Server“).
- `roles.unverified` und `roles.member` bekommt jeder Neuzugang automatisch – eine neue Rolle dort prüft Grumpy wie eine direkte Vergabe durch dich (unter deiner höchsten Rolle, keine Team-Rechte, kein Dashboard-Zugriff, außer du bist Administrator). Vor jeder Vergabe prüft Grumpy zusätzlich selbst, ob die Rolle harmlos ist.
- `roles.alert-ping` wird gepingt – eine nicht erwähnbare Rolle darfst du nur mit „@everyone erwähnen“ eintragen.

Die Bedeutung jedes Kanals steht in der [Konfiguration](Configuration).

## Häufige Probleme

**Menüpunkte „Module“ und „Kanäle & Rollen“ fehlen** – Du hast nicht den Hauptserver ausgewählt, oder dir fehlt der Bereich „Module und Einstellungen“ bzw. „Kanäle und Rollen“.

**Einstellungen eines Moduls lassen sich nicht speichern (403)** – Dir fehlt „Bearbeiten“ im Bereich dieses Moduls (siehe Tabelle oben), oder es ist Moderation, Willkommen oder Minecraft – die ändern nur Administratoren.

**„Rolle nicht vergebbar (…)“ / „Rolle nicht pingbar (…)“** – Siehe „Speichern und Validierung“ oben: Die neue Rolle liegt über deiner höchsten Rolle, hat Team-Rechte oder gibt Dashboard-Zugriff bzw. ist nicht erwähnbar.

**Modul eingeschaltet, aber Befehle fehlen** – Nach dem Umschalten den Bot neu starten.

**Einstellung gespeichert, Panel sieht alt aus** – Panels werden nicht automatisch neu gepostet, siehe oben.

## Siehe auch

- [Konfiguration](Configuration)
- [Einstellungen per Befehl (`/settings`)](GrumpySettings)
- [Audit-Log](Dashboard-Audit-Log)
