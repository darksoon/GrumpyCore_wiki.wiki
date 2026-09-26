# Changelog

> 🇬🇧 [English version](Changelog-EN)

Das vollständige Änderungsprotokoll steht im Repository: **[CHANGELOG.md](https://dev.sven-neurath.de/darksoon/GrumpyCore/src/branch/main/CHANGELOG.md)**. Hier nur die Kurzfassung. Welche Version bei dir läuft, zeigen das Startbanner in der Konsole (`GrumpyCore v…`) und das Dashboard unten links (Version + Commit).

## 2.4.0 — 2026-09-26

- **[Einrichtungsassistent](Setup-Wizard):** Ohne Token/Server-ID öffnet der Bot beim Start eine Einrichtungsseite im Browser (Code in der Konsole) – Token, Intents, Einladung, Server, Sprache und Dashboard ohne Config-Bearbeitung. Die Datei bleibt als zweiter Weg; `SETUP_WIZARD=false` schaltet den Assistenten ab.
- Pelican-Egg: `DISCORD_TOKEN` und `GUILD_ID` sind optional.

## 2.3.0 — 2026-09-26

- **Installation ohne Pelican:** Docker (`Dockerfile`, `docker-compose.yml`) und nativ mit systemd — siehe [Installation mit Docker](Installation-Docker) und [Installation ohne Container](Installation-Native).
- `npm run db:push` liest jetzt `.env` wie der Bot selbst (vorher landete die Datenbank bei nativer Installation am falschen Ort).
- Dashboard: Seitenname in der Kopfleiste bei Mitglieder/Rollen, Zähler-Vorlage zeigt `{count}`.

## 2.2.2 — 2026-09-26

- Dashboard: Mitgliederprofil ließ sich nicht öffnen (ungültige Bannergröße) — behoben.

## Versionierung

Grumpy folgt [SemVer](https://semver.org/lang/de/):

- **Patch** (`2.1.1`) – Fehlerbehebungen
- **Minor** (`2.2.0`) – neue Funktionen
- **Major** (`3.0.0`) – Änderungen, die bestehende Configs oder Abläufe brechen

## 2.2.1 – 2026-09-26

- **Radio:** Beim Senderwechsel prüft Grumpy den neuen Sender vorher (Adresse, Sicherheitsprüfung, Antwort, Audio). Ist er nicht erreichbar, läuft der bisherige Sender weiter, und es kommt eine verständliche Meldung („die Stream-Adresse existiert nicht mehr“ usw.). → [Radio](GrumpyMusic)
- ClubTime.FM, CoreTime.FM und ReplayFM aus den Standard-Sendern entfernt – die Stream-Adressen existieren nicht mehr bzw. gehören inzwischen Dritten. Standard sind jetzt TechnoBase.FM, HardBase.FM, HouseTime.FM und TranceBase.FM.

## 2.2.0 – 2026-09-26

- **Rollen-Verwaltung im Dashboard:** Rollen anlegen, bearbeiten (Rechte mit deutschen Erklärungen), verschieben, löschen und Mitgliedern geben oder entziehen – mit denselben Grenzen wie in Discord: nur unter der eigenen höchsten Rolle, nur eigene Rechte vergeben, Team- und Dashboard-Rollen nur für Administratoren. → [Dashboard: Rollen](Dashboard-Roles)
- **Mitglieder:** Suche und Profil (Level, Einladungen, Fälle, Tickets, Rollen auf Zeit, Geburtstag); Namen und Avatare statt IDs in allen Listen, fehlende Mitglieder werden nachgeladen, Ehemalige gekennzeichnet. → [Dashboard: Mitglieder](Dashboard-Member-Profiles)
- **Radio:** eigene Sender anlegen, bearbeiten, löschen, mit „Stream testen“; verfügbar in `/radio`, beim Dauerradio und beim Senderwechsel. Sender-URLs werden auch im allgemeinen Einstellungs-Editor gegen interne Ziele geprüft. → [Mitglieder & Moderation](Dashboard-Members#eigene-sender)
- **Texte:** Hilfetexte im Einstellungs-Editor am Code nachgeprüft und konkretisiert (u. a. XP-Boost, Eskalations-Dauer nur für Timeout); falsche Platzhalter-Hinweise korrigiert – Begrüßung `%user_mention%` usw., Geburtstage nur `{{user}}`, Ticket-Kanalname `{user}`/`{id}`, Sprachkanal `%user%`/`%user_id%`, Bitrate in kbit/s.

## 2.1.1 – 2026-09-26

Sicherheits-Update nach einer Sicherheitsprüfung des Dashboards. Die Schutzfunktionen im Überblick: [Schutzfunktionen](Security), [Rechtemodell](Permissions).

- **Rollen:** Jede Rolle, die Grumpy vergibt oder die Macht verleiht (Verifizierung, Geburtstag, Einladungs-/Level-Belohnung, Ticket-Team), wird beim Speichern wie eine direkte Vergabe geprüft und vor jeder automatischen Vergabe erneut. Dashboard-Zugriffsrollen gelten als gefährlich. `role-toggle`-Befehle nur mit „Rollen verwalten“; selbst wählbare Rollen vergeben keine Rollen mit (inzwischen) gefährlichen Rechten.
- **Pelican:** Der API-Schlüssel ist an die Panel-Adresse gebunden (neue Adresse → Schlüssel neu eingeben), nur `https://`, nur für Administratoren. Neue Umgebungsvariable `PELICAN_URL`.
- **Anfragen:** Anmeldung, CSRF-Schutz und Rate-Limit greifen am tatsächlich aufgerufenen Endpunkt und vor dem Verarbeiten der Anfrage; `trustProxy` vertraut standardmäßig nur noch dem Docker-Gateway; nach dem Login nur Weiterleitungen aufs Dashboard selbst.
- **Bilder:** Welcome-Hintergrund nur über den geschützten Abruf (`https://`), Pixelgrenze 4096 × 4096, höchstens zwei Vorschauen gleichzeitig.
- **Erwähnungen:** Der Geburtstagstext pingt nur das Geburtstagskind; Ping-Rollen (Tickets, Alarm, bestehende Ankündigungen/Feeds) werden gegen den Bearbeitenden geprüft.
- **Rechte:** Moduleinstellungen pro Bereich (Moderation, Willkommen, Minecraft nur Administratoren), Backup-Import respektiert die Rollenhierarchie, Ticket-Aktionen nur für sichtbare Tickets, Mod-Log pro Server, Sitzung nur mit gemeinsamem Server (höchstens 5 pro Person).
- **Sitzungen:** IDs nur gehasht gespeichert, 3 Tage Leerlauf-Grenze, „Überall abmelden“, `__Host-`-Cookie – bestehende Anmeldungen bleiben gültig.
- **Kleinere Punkte:** gesperrte Namensmuster als Platzhalter (`*`, `?`) statt regulärer Ausdrücke, keine internen Fehlertexte und Loopback-Ziele bei Minecraft, Backup-Export per POST, keine XP-/Bonus-Selbstbegünstigung, Zähler nur mit „Kanäle verwalten“, optionale Server-Allowlist (`dashboard.allowedGuildIds`), **Ticket-Panels neu posten** im Dashboard funktioniert wieder, echte 404 für unbekannte Dateipfade.

> **Beim Update beachten:** Alte Regex-Namensmuster in `welcome.yml` auf Platzhalter umstellen, bei Bedarf ein eigenes `sessionSecret` setzen. Siehe [Update & Deploy](Update-and-Deploy).

## 2.1.0 – 2026-09-26

- **Web-Dashboard** mit Discord-Login: Übersicht mit Trends, Modul-Schalter und Einstellungs-Editor, Tickets mit Transkripten, Fallhistorie, Verlosungen, Minecraft-Steuerung, Inhalte & Automationen, Mitglieder & Moderation, Rollenrechte pro Bereich, Server-Backup mit Import-Vorschau. → [Dashboard](Dashboard)
- **Neue Module:** [Minecraft](GrumpyMinecraft), [Rollen auf Zeit](GrumpyTempRoles), [Einladungen](GrumpyInvites), [Embed-Builder](GrumpyEmbed), [Events](GrumpyEvents), [Ankündigungen](GrumpyAnnouncements), [Verlosungen](GrumpyGiveaways), [Server-Statistik](GrumpyServerstats), [RSS](GrumpyRss), [YouTube](GrumpyYoutube)/[Twitch](GrumpyTwitch), [Trigger](GrumpyTriggers) und der zentrale Befehl [`/settings`](GrumpySettings).
- **Erweiterungen:** Sticky Roles, Boost-Ankündigungen, `/mod nuke`, `/mod purge`, `/mod slowmode`, Abgleich mit der URLhaus-Liste, Modlog-Suche und -Export, Leveling-Saisons, Ticket-Statistik u. a.
- Sicherheits-Audit umgesetzt (u. a. SSRF-Schutz der Banner-Vorschau, strengere Ticket- und Einstellungsrechte).

## 2.0.0

Ausgangsstand der 2.x-Reihe (letzter Release-Tag `v2.0.0-build.31`, 2026-06-01).

## Siehe auch

- [Update & Deploy](Update-and-Deploy)
