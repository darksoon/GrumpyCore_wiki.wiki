# Ersteinrichtung

> 🇬🇧 [English version](First-Setup-EN)

Diese Seite führt dich vom leeren Discord-Developer-Portal bis zum laufenden Grumpy auf deinem Server. Vorher solltest du Grumpy [installiert](Installation) haben.

> **Einfacher:** Der [Einrichtungsassistent](Setup-Wizard) erledigt die Schritte 1–3 im Browser: Token prüfen, Intents einschalten, einladen, Server wählen, Dashboard einrichten. Diese Seite beschreibt den Weg per Hand und was dahintersteckt.

## 1. Discord-Anwendung anlegen

1. Öffne das [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**, Namen vergeben.
2. Links **Bot** öffnen.
3. **Reset Token** → Token kopieren und sicher aufbewahren. Der Token gehört in `configs/config.yml` (`token`) oder in die Umgebungsvariable `DISCORD_TOKEN` – niemals in Git oder in einen Chat.
4. **Public Bot** ausschalten, wenn nur du den Bot einladen können sollst.
5. Unter **Privileged Gateway Intents** einschalten:

| Intent | Warum |
|---|---|
| **Server Members Intent** | Begrüßung, Verifizierung, Sticky Roles, Einladungen, Level, Dashboard-Rechteprüfung |
| **Message Content Intent** | Auto-Mod, Trigger, XP für Nachrichten, News-DM-Ablauf |

Den **Presence Intent** braucht Grumpy nicht.

Grumpy verbindet sich mit diesen Gateway-Intents: `Guilds`, `GuildMessages`, `GuildMembers`, `GuildModeration`, `GuildVoiceStates`, `GuildMessageReactions`, `GuildInvites`, `GuildWebhooks`, `GuildIntegrations`, `DirectMessages`, `MessageContent`. Fehlt ein privilegierter Intent im Portal, beendet Discord die Verbindung mit Code 4014 und Grumpy beendet sich (siehe [Fehlersuche](Troubleshooting)).

## 2. Bot einladen

Unter **OAuth2 → URL Generator** die Scopes **`bot`** und **`applications.commands`** wählen.

Am einfachsten gibst du dem Bot **Administrator**. Wenn du Rechte einzeln vergeben willst, braucht Grumpy je nach genutzten Modulen:

| Recht | Wofür |
|---|---|
| Kanäle ansehen, Nachrichten senden, Links einbetten, Dateien anhängen, Nachrichtenverlauf lesen, Reaktionen hinzufügen | Grundfunktionen, Embeds, Bildkarten, Transkripte |
| Nachrichten verwalten | Auto-Mod, `/mod purge`, Sternwand, Panels aufräumen |
| Rollen verwalten | Verifizierung, Level-Belohnungen, Selbst wählbare Rollen, Rollen auf Zeit, Geburtstagsrolle |
| Kanäle verwalten | Tickets, eigene Sprachkanäle, Server-Zähler, `/mod slowmode`, `/mod nuke` |
| Mitglieder moderieren (Timeout), kicken, bannen | Moderation, Eskalation, Raid-Schutz |
| Server verwalten | Einladungen erfassen (Invite-Liste lesen) |
| Audit-Log anzeigen | Sticky Roles (Kick/Bann erkennen) |
| Öffentliche Threads erstellen | Diskussions-Threads bei Vorschlägen |
| Verbinden, Sprechen, Mitglieder verschieben | Radio und eigene Sprachkanäle |

Die Rolle des Bots muss in der Rollenliste **über** allen Rollen stehen, die er vergeben oder entziehen soll.

Zusätzlich für das [Dashboard](Dashboard): Unter **OAuth2 → Redirects** `<publicUrl>/auth/callback` eintragen und das **Client Secret** kopieren.

## 3. Minimal-Konfiguration

Beim allerersten Start ohne `configs/config.yml` schreibt Grumpy eine Vorlage und **beendet sich absichtlich** (Exit-Code 0, damit Pelican/Docker nicht in eine Neustart-Schleife geraten). Pelican-Nutzer bekommen die Datei schon vom Installer.

Mindestens nötig sind:

```yaml
token: "DEIN_BOT_TOKEN"        # oder Env DISCORD_TOKEN
guildId: "123456789012345678"  # oder Env GUILD_ID – dein Hauptserver
language: "de"                 # de | en
```

IDs kopierst du in Discord mit aktiviertem **Entwicklermodus** (Einstellungen → Erweitert) per Rechtsklick → *ID kopieren*.

Danach die Kanäle und Rollen eintragen, die du nutzen willst – z. B.:

```yaml
channels:
  welcome: "…"     # Begrüßung und Abschied
  verify: "…"      # Verifizierungs-Button
  mod-log: "…"     # Mod-Log und Server-Audit
  support: "…"     # Ticket-Panel
  help: "…"        # Help-Hub
roles:
  unverified: "…"  # beim Beitritt, bis zur Verifizierung
  member: "…"      # nach der Verifizierung
```

Alle Schlüssel erklärt die [Konfiguration](Configuration). Module, die du nicht brauchst, schaltest du unter `addons:` aus.

## 4. Zweiter Start

Beim Start passiert Folgendes:

1. **Auto-Heal** ergänzt fehlende Schalter und Kanal-Platzhalter in `config.yml`.
2. Jedes Modul mit eigenen Einstellungen legt `configs/modules/<modul>.yml` mit Standardwerten an.
3. Slash-Befehle werden **nur für den Server in `guildId`** registriert – sie sind sofort da, ohne Discord-Cache.
4. Panels werden automatisch gepostet, sobald ihr Kanal gesetzt ist und noch keines existiert:
   - Verifizierungs-Panel in `channels.verify` (wenn die Verifizierung in `welcome.yml` an ist),
   - Ticket-Panels (Kanal aus `tickets.yml`, sonst `channels.support`),
   - Help-Hub in `channels.help`,
   - Passiv-Radio in `channels.radio` bzw. `music.yml`, falls eingeschaltet.
5. In der Konsole erscheint die Tabelle **„GrumpyCore — Setup Status“** mit ✅/❌ für Kanäle, Rollen und Panels.
6. Die Zeile `Grumpy Bot is ready.` zeigt: alles läuft.

Wird ein gepostetes Panel gelöscht, stellt Grumpy es beim nächsten Start wieder her. Von Hand geht das mit `/welcome setup-verify`, `/tickets setup-panel` und `/help redeploy`.

## 5. Erste Schritte in Discord

| Befehl | Wozu |
|---|---|
| `/ping` | Lebt der Bot? Zeigt die Latenz. |
| `/botstatus` | Latenz, Laufzeit, Speicher, aktive Module und Kennzahlen |
| `/settings show` | Aktuelle Modul-Schalter und Kanäle |
| `/settings channel` | Einen zentralen Kanal setzen, ohne die Datei zu öffnen |
| `/welcome preview` | Begrüßung testen |
| `/help show` | Übersicht der Befehle |

Bequemer geht vieles im [Dashboard](Dashboard). Dafür den `dashboard:`-Block in der [Konfiguration](Configuration) ausfüllen.

## Checkliste

- [ ] Token und `guildId` gesetzt
- [ ] Server Members und Message Content Intent aktiv
- [ ] Bot mit `bot` + `applications.commands` eingeladen, Bot-Rolle hoch genug
- [ ] Wichtige Kanäle und Rollen eingetragen, nicht benötigte Module unter `addons:` aus
- [ ] Setup-Status in der Konsole geprüft
- [ ] Optional: Dashboard, Fehler-Webhook (`errorWebhook`), Datei-Logging

## Siehe auch

- [Konfiguration](Configuration)
- [Befehlsübersicht](Command-Reference)
- [Rechtemodell](Permissions)
- [Fehlersuche](Troubleshooting)
