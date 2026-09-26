# Changelog

> 🇬🇧 [English version](Changelog-EN)

Das vollständige Änderungsprotokoll steht im Repository: **[CHANGELOG.md](https://dev.sven-neurath.de/darksoon/GrumpyCore/src/branch/main/CHANGELOG.md)**. Hier nur die Kurzfassung. Welche Version bei dir läuft, zeigen das Startbanner in der Konsole (`GrumpyCore v…`) und das Dashboard unten links (Version + Commit).

## Versionierung

Grumpy folgt [SemVer](https://semver.org/lang/de/):

- **Patch** (`2.1.1`) – Fehlerbehebungen
- **Minor** (`2.2.0`) – neue Funktionen
- **Major** (`3.0.0`) – Änderungen, die bestehende Configs oder Abläufe brechen

## 2.1.0 – 2026-09-26

- **Web-Dashboard** mit Discord-Login: Übersicht mit Trends, Modul-Schalter und Einstellungs-Editor, Tickets mit Transkripten, Fallhistorie, Verlosungen, Minecraft-Steuerung, Inhalte & Automationen, Mitglieder & Moderation, Rollenrechte pro Bereich, Server-Backup mit Import-Vorschau. → [Dashboard](Dashboard)
- **Neue Module:** [Minecraft](GrumpyMinecraft), [Rollen auf Zeit](GrumpyTempRoles), [Einladungen](GrumpyInvites), [Embed-Builder](GrumpyEmbed), [Events](GrumpyEvents), [Ankündigungen](GrumpyAnnouncements), [Verlosungen](GrumpyGiveaways), [Server-Statistik](GrumpyServerstats), [RSS](GrumpyRss), [YouTube](GrumpyYoutube)/[Twitch](GrumpyTwitch), [Trigger](GrumpyTriggers) und der zentrale Befehl [`/settings`](GrumpySettings).
- **Erweiterungen:** Sticky Roles, Boost-Ankündigungen, `/mod nuke`, `/mod purge`, `/mod slowmode`, Abgleich mit der URLhaus-Liste, Modlog-Suche und -Export, Leveling-Saisons, Ticket-Statistik u. a.
- Sicherheits-Audit umgesetzt (u. a. SSRF-Schutz der Banner-Vorschau, strengere Ticket- und Einstellungsrechte).

## 2.0.0

Ausgangsstand der 2.x-Reihe (letzter Release-Tag `v2.0.0-build.31`, 2026-06-01).

## Siehe auch

- [Update & Deploy](Update-and-Deploy)
