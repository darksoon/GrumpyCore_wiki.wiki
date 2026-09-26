# GrumpyCore – Wiki

> 🇬🇧 [English version](Home-EN)

![Grumpy](images/grumpy-banner.webp)

**Grumpy** (GrumpyCore) ist ein selbst gehosteter, modularer Discord-Bot von **darksoon**, gebaut für Minetechworld.de. Er bündelt Moderation, Verifizierung, Tickets, Community-Funktionen, Feeds und eine Minecraft-Anbindung in einem Bot – und bringt ein eigenes **Web-Dashboard** mit Discord-Login mit.

Jedes der 28 Module lässt sich einzeln an- und abschalten. Eingestellt wird über YAML-Dateien, Slash-Befehle oder bequem im Dashboard.

Aktueller Stand dieses Wikis: **Version 2.2.1** (siehe [Changelog](Changelog)).

---

## Schnellstart

1. **Installieren** – als Pelican-Server, per Docker oder nativ mit Node.js → [Installation](Installation)
2. **Starten und im Browser einrichten** – der [Einrichtungsassistent](Setup-Wizard) prüft Token und Intents, lädt den Bot ein und richtet Server und Dashboard ein, ganz ohne Config-Bearbeitung. Klassisch per Datei: [Ersteinrichtung](First-Setup) und [Konfiguration](Configuration)
3. **Im [Dashboard](Dashboard) Kanäle, Rollen und Module einstellen** – oder in `configs/config.yml`
4. **Module einrichten** – z. B. [Verifizierung](GrumpyWelcome), [Tickets](GrumpyTickets), [Level & XP](GrumpyLeveling)

Alle Befehle auf einen Blick: [Befehlsübersicht](Command-Reference). Wenn etwas hakt: [Fehlersuche](Troubleshooting).

---

## Module

„Dashboard“ sagt, ob du das Modul im Web-Dashboard bedienen kannst und wo. Die Modulnamen entsprechen den Namen im Dashboard.

### Moderation & Sicherheit

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Moderation](GrumpyMod) | Verwarnungen, Timeouts, Banns, Auto-Mod, Anti-Nuke, Reports, Server-Audit-Log | ja – Module, Verwalten → Fallhistorie | `/mod warn` |
| [Willkommen](GrumpyWelcome) | Begrüßung, Verifizierung mit CAPTCHA, Raid-Schutz, Sticky Roles | ja – Module → Willkommen | `/welcome setup-verify` |

### Community & Engagement

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Level & XP](GrumpyLeveling) | XP für Nachrichten und Sprachkanäle, Rang-Karten, Belohnungsrollen | ja – Module, Mitglieder & Moderation → Level & XP | `/rank` |
| [Selbst wählbare Rollen](GrumpyReactionRoles) | Rollen über Schaltflächen oder Auswahlmenüs | ja – Inhalte & Automationen → Selbst wählbare Rollen | `/reactionrole panel create` |
| [Vorschläge](GrumpySuggestions) | Vorschläge mit Abstimmung und Status | ja – Mitglieder & Moderation → Vorschläge | `/suggestion submit` |
| [Umfragen](GrumpyPolls) | Umfragen mit Live-Ergebnis | ja – Inhalte & Automationen → Inhalte erstellen | `/poll create` |
| [Sternwand](GrumpyStarboard) | Beliebte Nachrichten sammeln (Starboard) | ja – Mitglieder & Moderation → Sternwand | `/starboard top` |
| [Verlosungen](GrumpyGiveaways) | Zeitgesteuerte Giveaways mit Neuauslosung | ja – Verwalten → Verlosungen | `/giveaway start` |
| [Events](GrumpyEvents) | Events mit Zusagen und Start-Ping | ja – Inhalte & Automationen → Inhalte erstellen | `/event create` |
| [Geburtstage](GrumpyBirthdays) | Glückwünsche und Geburtstagsrolle | ja – Mitglieder & Moderation → Geburtstage | `/birthday set` |
| [Einladungen](GrumpyInvites) | Invite-Tracking, Rangliste, Belohnungsrollen | ja – Mitglieder & Moderation → Einladungen | `/invites stats` |
| [Sprachkanäle](GrumpyVoice) | Join-to-Create: eigener Sprachkanal pro Nutzer | ja – nur Einstellungen (Module) | `/voice rename` |
| [Radio](GrumpyMusic) | Internet-Radio im Sprachkanal, auch im Dauerbetrieb | ja – Module, Mitglieder & Moderation → Radio (inkl. eigener Sender) | `/radio start` |

### Support

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Tickets](GrumpyTickets) | Ticket-Panels, Formulare, Claim, Transkripte, Bewertung | ja – Module, Verwalten → Tickets (inkl. Panels neu posten) | `/tickets setup-panel` |
| [Hilfe](GrumpyHelp) | Automatisch gepflegter Help-Hub mit Modul-Auswahl | ja – nur Einstellungen (Module) | `/help` |

### Benachrichtigungen & Feeds

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Ankündigungen](GrumpyAnnouncements) | Geplante und wiederkehrende Ankündigungen | ja – Inhalte & Automationen → Inhalte erstellen | `/announce create` |
| [News](GrumpyNews) | Strukturierte News-Posts per DM an den Bot | ja – nur Einstellungen (Module) | – (DM an Grumpy) |
| [RSS](GrumpyRss) | RSS-/Atom-Feeds in Kanäle posten | ja – Inhalte & Automationen → Feeds | `/rss add` |
| [YouTube](GrumpyYoutube) | Meldung bei neuen Videos | ja – Inhalte & Automationen → Feeds | `/youtube add` |
| [Twitch](GrumpyTwitch) | Live-Meldungen für Streams | ja – Inhalte & Automationen → Feeds | `/twitch add` |
| [Erinnerungen](GrumpyReminders) | Persönliche Erinnerungen per DM | nein (persönlicher Befehl) | `/remind add` |

### Server-Werkzeuge

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Einstellungen](GrumpySettings) | Module schalten und Kanäle setzen per Slash-Befehl | ja – Module, Kanäle & Rollen | `/settings show` |
| [Eigene Befehle](GrumpyCommands) | Selbst definierte Befehle (Text, Embed, Rolle) | ja – Inhalte & Automationen → Befehle & Trigger | `/cc add` |
| [Trigger](GrumpyTriggers) | Automatische Antworten auf Stichwörter | ja – Inhalte & Automationen → Befehle & Trigger | `/trigger add` |
| [Embed-Builder](GrumpyEmbed) | Embeds interaktiv bauen, ohne JSON | ja – Inhalte & Automationen → Inhalte erstellen | `/embed build` |
| [Rollen auf Zeit](GrumpyTempRoles) | Rollen befristet vergeben, automatischer Entzug | ja – Mitglieder & Moderation → Rollen auf Zeit | `/temprole add` |
| [Server-Statistik](GrumpyServerstats) | Zähler als Kanalnamen (Mitglieder, Boosts, Spieler …) | ja – Inhalte & Automationen → Server-Zähler | `/serverstats add` |

### Dashboard-Funktionen ohne eigenes Modul

| Funktion | Zweck | Dashboard | Befehl |
|---|---|---|---|
| [Rollen](Dashboard-Roles) | Server-Rollen ansehen, anlegen, bearbeiten, verschieben, löschen und vergeben | Mitglieder & Moderation → Rollen | – |
| [Mitglieder](Dashboard-Member-Profiles) | Mitgliederliste mit Suche und Profil (Level, Einladungen, Fälle, Tickets, Rollen auf Zeit, Geburtstag) | Mitglieder & Moderation → Mitglieder | – |
| [Server-Backup](Dashboard-Backup) | Serverstruktur exportieren und importieren | Server-Backup | – |

![Dashboard-Übersicht mit Schnellzugriffen, Kennzahlen, Entwicklung und letzter Aktivität](images/dashboard/uebersicht.webp)

*Beispieldaten: Dashboard-Übersicht mit Schnellzugriffen, Kennzahlen, Entwicklung und letzter Aktivität*

### Minecraft

| Modul | Zweck | Dashboard | Wichtigster Befehl |
|---|---|---|---|
| [Minecraft](GrumpyMinecraft) | Serverstatus, Live-Status-Embed, Start-/Stopp-Meldungen, optional Pelican-Steuerung | ja – Module, Verwalten → Minecraft | `/mc status` |

---

## Weiterlesen

- **Dashboard:** [Einstieg & Zugriff](Dashboard) · [Übersicht & Trends](Dashboard-Overview) · [Einstellungen](Dashboard-Settings) · [Inhalte & Automationen](Dashboard-Content) · [Mitglieder & Moderation](Dashboard-Members) · [Mitglieder](Dashboard-Member-Profiles) · [Rollen](Dashboard-Roles) · [Minecraft](Dashboard-Minecraft) · [Server-Backup](Dashboard-Backup) · [Audit-Log](Dashboard-Audit-Log)
- **Sicherheit & Rechte:** [Rechtemodell](Permissions) · [Schutzfunktionen](Security)
- **Betrieb:** [Update & Deploy](Update-and-Deploy) · [Backups & Logs](Backups-and-Logs) · [Fehlersuche](Troubleshooting) · [Changelog](Changelog)

## Technik

| Was | Womit |
|---|---|
| Framework | [Sapphire](https://sapphirejs.dev) + discord.js 14, TypeScript |
| Datenbank | Prisma 7 mit SQLite (libsql); andere Datenbanken unterstützt der aktuelle Build nicht |
| Dashboard | Fastify im Bot-Prozess, React-Oberfläche, Discord-OAuth2 |
| Sprachen | Deutsch und Englisch (`language` in `config.yml`) |
| Quellcode | [GrumpyCore auf Forgejo](https://dev.sven-neurath.de/darksoon/GrumpyCore) |
