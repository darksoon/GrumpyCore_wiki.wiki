# Konfiguration

> 🇬🇧 [English version](Configuration-EN)

Grumpy liest seine Einstellungen aus zwei Ebenen:

| Ebene | Datei | Inhalt |
|---|---|---|
| **Zentrale Config** | `configs/config.yml` | Token, Hauptserver, Sprache, Modul-Schalter, zentrale Kanäle und Rollen, Presence, Logging, Dashboard |
| **Modul-Einstellungen** | `configs/modules/<modul>.yml` | Verhalten einzelner Module (Texte, Grenzwerte, Panels …) |

Viele Module ohne YAML (Feeds, Trigger, Eigene Befehle …) speichern ihre Einträge in der **Datenbank** und werden per Befehl oder im Dashboard gepflegt.

Du kannst fast alles auch im [Dashboard](Dashboard-Settings) bearbeiten. Der Ordner `configs/` lässt sich mit der Umgebungsvariable `CONFIG_DIR` verlegen.

## config.yml – Referenz

### Grundwerte

| Key | Standard | Bedeutung |
|---|---|---|
| `token` | – (Pflicht) | Bot-Token. Wird von der Env-Variable `DISCORD_TOKEN` überschrieben. |
| `guildId` | – (Pflicht) | ID des **Hauptservers**. Slash-Befehle werden nur hier registriert; globale Einstellungen im Dashboard lassen sich nur hier ändern. Env: `GUILD_ID`. |
| `language` | `de` | Sprache der Bot-Texte: `de` oder `en` |
| `errorWebhook` | leer | Discord-Webhook-URL für Absturz- und Fehlermeldungen (siehe [Backups & Logs](Backups-and-Logs#fehler-webhook)) |
| `twitchClientId` | leer | Client-ID einer Twitch-App (dev.twitch.tv). Ohne sie bleibt das [Twitch-Modul](GrumpyTwitch) inaktiv. |
| `twitchClientSecret` | leer | Client-Secret der Twitch-App |

### `addons` – Modul-Schalter

Jedes Modul lässt sich einzeln abschalten. Standard ist überall `true`. Ein abgeschaltetes Modul wird beim Start gar nicht geladen: keine Befehle, keine Listener, keine Hintergrundjobs.

> **Wichtig:** Schalter wirken erst **nach einem Neustart** – egal ob du sie in der Datei, per `/settings addon` oder im Dashboard änderst.

| Key | Modul |
|---|---|
| `addons.welcome` | [Willkommen & Verifizierung](GrumpyWelcome) |
| `addons.mod` | [Moderation](GrumpyMod) |
| `addons.tickets` | [Tickets](GrumpyTickets) |
| `addons.news` | [News](GrumpyNews) |
| `addons.voice` | [Sprachkanäle](GrumpyVoice) |
| `addons.help` | [Hilfe](GrumpyHelp) |
| `addons.customcmd` | [Eigene Befehle](GrumpyCommands) |
| `addons.music` | [Radio](GrumpyMusic) |
| `addons.reactionroles` | [Selbst wählbare Rollen](GrumpyReactionRoles) |
| `addons.leveling` | [Level & XP](GrumpyLeveling) |
| `addons.suggestions` | [Vorschläge](GrumpySuggestions) |
| `addons.polls` | [Umfragen](GrumpyPolls) |
| `addons.starboard` | [Sternwand](GrumpyStarboard) |
| `addons.reminders` | [Erinnerungen](GrumpyReminders) |
| `addons.birthdays` | [Geburtstage](GrumpyBirthdays) |
| `addons.rss` | [RSS](GrumpyRss) |
| `addons.giveaways` | [Verlosungen](GrumpyGiveaways) |
| `addons.serverstats` | [Server-Statistik](GrumpyServerstats) |
| `addons.announcements` | [Ankündigungen](GrumpyAnnouncements) |
| `addons.events` | [Events](GrumpyEvents) |
| `addons.settings` | [Einstellungen (`/settings`)](GrumpySettings) |
| `addons.youtube` | [YouTube](GrumpyYoutube) |
| `addons.twitch` | [Twitch](GrumpyTwitch) |
| `addons.triggers` | [Trigger](GrumpyTriggers) |
| `addons.invites` | [Einladungen](GrumpyInvites) |
| `addons.embed` | [Embed-Builder](GrumpyEmbed) |
| `addons.temproles` | [Rollen auf Zeit](GrumpyTempRoles) |
| `addons.minecraft` | [Minecraft](GrumpyMinecraft) |

### `channels` – zentrale Kanäle

Alle Kanal-IDs an einer Stelle. Leer lassen, wenn du die Funktion nicht nutzt. Im Dashboard: **Kanäle & Rollen**; per Befehl: `/settings channel`.

| Key | Standard | Wofür |
|---|---|---|
| `channels.welcome` | leer | Begrüßungs- und Abschiedsnachrichten |
| `channels.verify` | leer | Verifizierungs-Panel (wird automatisch gepostet) |
| `channels.mod-log` | leer | Mod-Log, Server-Audit, Dashboard-Änderungen |
| `channels.alert` | leer | Anti-Nuke- und Raid-Alarme |
| `channels.staff` | leer | Staff-Kanal für manuelle Mod-Aktionen/Meldungen |
| `channels.support` | leer | Ticket-Panel (Fallback, wenn ein Panel keinen eigenen Kanal hat) |
| `channels.ticket-log` | leer | Ticket-Protokolle und Transkripte |
| `channels.news` | leer | Zielkanal für [News](GrumpyNews) |
| `channels.voice-lobby` | leer | Lobby für „Join to Create“ ([Sprachkanäle](GrumpyVoice)) |
| `channels.help` | leer | Help-Hub (wird automatisch gepostet) |
| `channels.radio` | leer | Sprachkanal für das Passiv-Radio |
| `channels.suggestions` | leer | Vorschläge-Board (Fallback für `suggestions.yml`) |
| `channels.starboard` | leer | Sternwand-Kanal (Fallback für `starboard.yml`) |
| `channels.levelup` | leer | Level-up-Karten: leer = im selben Kanal, `dm` = per Direktnachricht, sonst Kanal-ID |

> Modul-Kanäle mit eigenem `channelId` in der Modul-YAML haben Vorrang. Ist dort nichts gesetzt, nimmt Grumpy den zentralen Kanal.

### `roles` – zentrale Rollen

| Key | Standard | Wofür |
|---|---|---|
| `roles.unverified` | leer | Wird beim Beitritt vergeben und nach der Verifizierung entfernt |
| `roles.member` | leer | Wird nach erfolgreicher Verifizierung vergeben |
| `roles.support` | `[]` | Rollen, die auf `/report`-Meldungen reagieren dürfen (zusätzlich zu „Mitglieder moderieren“). **Nicht** für Tickets – Ticket-Zugriff steht pro Kategorie in `tickets.yml`. |
| `roles.alert-ping` | leer | Rolle, die bei Anti-Nuke-Alarmen gepingt wird (optional) |

### `presence` – Status unter dem Bot-Namen

| Key | Standard | Bedeutung |
|---|---|---|
| `presence.enabled` | `true` | Eigene Aktivitäten anzeigen (verhindert Discords automatisches „Im Sprachchat“) |
| `presence.status` | `online` | `online`, `idle`, `dnd` oder `invisible` |
| `presence.rotateSeconds` | `60` | Wechselintervall der Aktivitäten (15–3600 s) |
| `presence.activities` | 3 Beispiele | Liste von Texten, max. 128 Zeichen |

Format einer Aktivität: `"<Verb> <Text>"` mit `Watching`, `Playing`, `Listening to`, `Streaming` oder `Competing in`. Ohne bekanntes Verb wird der Text als Custom Status angezeigt – dann ist er im Mitglieder-Panel vollständig sichtbar. Bei `Watching`/`Listening to` zeigt Discord das Verb nur im Profil-Popup.

### `logging` – Datei-Logs

| Key | Standard | Bedeutung |
|---|---|---|
| `logging.enabled` | `true` | Konsolenausgabe zusätzlich in `logs/latest.log` schreiben |
| `logging.dir` | `logs` | Log-Ordner (relativ zum Arbeitsverzeichnis) |
| `logging.retentionDays` | `7` | Archivierte Logs so viele Tage behalten (0 = für immer, max. 365) |
| `logging.captureStderr` | `true` | Auch Fehlerausgabe (stderr) mitschreiben |
| `logging.maxSizeMb` | `50` | `latest.log` im laufenden Betrieb ab dieser Größe rotieren (0 = nie) |

Details: [Backups & Logs](Backups-and-Logs#logs).

### `dashboard` – Web-Dashboard

Standardmäßig aus. Einrichtung und Bedienung: [Dashboard](Dashboard).

| Key | Standard | Bedeutung |
|---|---|---|
| `dashboard.enabled` | `false` | Dashboard starten |
| `dashboard.port` | `3100` | Port des eingebauten Webservers |
| `dashboard.host` | `0.0.0.0` | Adresse, auf der gelauscht wird |
| `dashboard.publicUrl` | `https://dash.minetechworld.de` | Öffentliche Adresse hinter dem Reverse-Proxy. Die OAuth-Weiterleitung ist `<publicUrl>/auth/callback`. Bei `https://` werden Cookies als `Secure` gesetzt. |
| `dashboard.clientId` | leer | Client-ID der Discord-App. Env `DASHBOARD_CLIENT_ID` hat Vorrang. |
| `dashboard.clientSecret` | leer | Client-Secret der Discord-App. Env `DASHBOARD_CLIENT_SECRET` hat Vorrang. |
| `dashboard.sessionSecret` | leer | Schlüssel für signierte Cookies. Leer = wird aus dem Client-Secret abgeleitet (bleibt über Neustarts gleich); seit 2.1.1 steht dann beim Start eine Warnung im Log. Besser ein eigenes, zufälliges Secret setzen – ein Wechsel meldet einmalig alle ab. Env `DASHBOARD_SESSION_SECRET` hat Vorrang. |
| `dashboard.trustProxy` | `172.18.0.1`, `127.0.0.1`, `::1` | Adressen/Netze des Reverse-Proxys, deren `X-Forwarded-For` vertraut wird – Standard ist nur das Docker-Gateway, über das der Proxy den Container erreicht, plus Loopback. So eng wie möglich setzen. Der bis 2.1.0 gültige Standard (`127.0.0.1`, `::1`, `172.16.0.0/12`) wird automatisch auf den neuen umgestellt, wenn er unverändert in der Datei steht. |
| `dashboard.allowedGuildIds` | `[]` | Optional: nur diese Server-IDs im Dashboard zulassen. Leer = alle Server, auf denen Grumpy ist. Wer auf keinem der erlaubten Server Mitglied ist, kann sich nicht anmelden. |
| `dashboard.access.enabled` | nicht gesetzt | Rollenregeln für den Dashboard-Zugriff aktivieren |
| `dashboard.access.roles` | nicht gesetzt | Liste (max. 30) aus `roleId` und `grants` (Bereich → `view` oder `edit`) |

Fehlen Client-ID oder Secret, startet das Dashboard nicht; die Konsole nennt den Grund (`[dashboard] enabled but not started: …`).

Den `access`-Block pflegst du am besten im Dashboard unter **Dashboard-Zugriff** (siehe [Dashboard](Dashboard)). Beispiel:

```yaml
dashboard:
  access:
    enabled: true
    roles:
      - roleId: "123456789012345678"
        grants:
          tickets: edit
          cases: view
```

Mögliche Bereiche für `grants`: `overview`, `modules`, `core`, `tickets`, `cases`, `giveaways`, `minecraft`, `create`, `reactionroles`, `commands`, `feeds`, `counters`, `leveling`, `temproles`, `invites`, `starboard`, `suggestions`, `birthdays`, `radio`.

### Beispiel einer kompletten config.yml

```yaml
token: "BOT_TOKEN"
guildId: "123456789012345678"
language: "de"
errorWebhook: ""
twitchClientId: ""
twitchClientSecret: ""

addons:
  welcome: true
  mod: true
  tickets: true
  music: false          # Radio nicht gebraucht
  # … alle übrigen Module, fehlende ergänzt Auto-Heal mit true

channels:
  welcome: "…"
  verify: "…"
  mod-log: "…"
  alert: "…"
  support: "…"
  ticket-log: "…"
  help: "…"
  levelup: ""

roles:
  unverified: "…"
  member: "…"
  support: ["…"]
  alert-ping: ""

presence:
  enabled: true
  status: "online"
  rotateSeconds: 60
  activities:
    - "Playing /help"

logging:
  enabled: true
  dir: "logs"
  retentionDays: 7
  captureStderr: true
  maxSizeMb: 50

dashboard:
  enabled: true
  port: 3100
  host: "0.0.0.0"
  publicUrl: "https://dash.example.org"
  clientId: ""          # besser per Env
  clientSecret: ""      # besser per Env
  sessionSecret: ""
```

## Auto-Heal

Bei jedem Start repariert Grumpy `config.yml`, ohne deine Werte oder Kommentare anzufassen:

- fehlende `addons.*`-Schalter werden mit `true` ergänzt,
- fehlende `channels.*`-Einträge bekommen den Platzhalter `CHANNEL_ID` (bzw. leer bei `levelup`),
- fehlende Blöcke `logging`, `presence` und `dashboard` werden mit Standardwerten angelegt,
- veraltete Schlüssel (`message-ids`, `ownerIds`) werden entfernt.

Die Konsole meldet dann `auto-healed configs/config.yml — …`. Ist ein Abschnitt kaputt (z. B. `addons:` als Liste statt als Schlüssel/Wert-Block), bricht Grumpy mit einer verständlichen Meldung ab. Nach einem Update musst du die Datei also nicht von Hand anpassen – nur neue IDs eintragen.

## Modul-YAMLs

Beim ersten Start legt jedes Modul mit eigenen Einstellungen `configs/modules/<modul>.yml` mit Standardwerten an. Im Dashboard findest du sie unter **Module → <Modulname>**.

| Datei | Modul |
|---|---|
| `welcome.yml` | [Willkommen & Verifizierung](GrumpyWelcome) |
| `mod.yml` | [Moderation](GrumpyMod) |
| `tickets.yml` | [Tickets](GrumpyTickets) |
| `voice.yml` | [Sprachkanäle](GrumpyVoice) |
| `help.yml` | [Hilfe](GrumpyHelp) |
| `music.yml` | [Radio](GrumpyMusic) |
| `reactionroles.yml` | [Selbst wählbare Rollen](GrumpyReactionRoles) |
| `leveling.yml` | [Level & XP](GrumpyLeveling) |
| `suggestions.yml` | [Vorschläge](GrumpySuggestions) |
| `polls.yml` | [Umfragen](GrumpyPolls) |
| `starboard.yml` | [Sternwand](GrumpyStarboard) |
| `birthdays.yml` | [Geburtstage](GrumpyBirthdays) |
| `news.yml` | [News](GrumpyNews) |
| `invites.yml` | [Einladungen](GrumpyInvites) |
| `minecraft.yml` | [Minecraft](GrumpyMinecraft) |

Alle übrigen Module (Ankündigungen, Events, Verlosungen, RSS, YouTube, Twitch, Trigger, Eigene Befehle, Embed-Builder, Rollen auf Zeit, Server-Statistik, Erinnerungen) haben keine YAML – ihre Einträge liegen in der Datenbank.

**Änderungen übernehmen:** Das Dashboard lädt die Datei nach dem Speichern sofort neu. Wenn du die Datei von Hand bearbeitest, nutze den `reload`-Unterbefehl des Moduls (z. B. `/mod reload`, `/welcome reload`, `/tickets reload`, `/voice reload`, `/radio reload`, `/help reload`, `/birthday reload`, `/invites reload`) oder starte neu.

### Was passiert bei Fehlern in einer Modul-YAML?

Grumpy geht so schonend wie möglich vor:

1. **Fehlende Felder** (neu in einer späteren Version) werden mit Standardwerten ergänzt und in die Datei geschrieben. Kommentare und deine Werte bleiben.
2. **Einzelne ungültige Werte** (falscher Typ, Tippfehler in einem Auswahlwert, kaputter Listeneintrag): **nur dieses Feld** fällt auf den Standard zurück, der Rest gilt weiter. Der falsche Wert bleibt in der Datei stehen, damit du ihn korrigieren kannst. Konsole und Fehler-Webhook listen die betroffenen Felder.
3. **Datei gar nicht lesbar** (YAML-Syntaxfehler, keine Schlüssel/Wert-Struktur): Deine Datei wird als `<modul>.broken.yml` gesichert und durch Standardwerte ersetzt. Auch das meldet Grumpy in Konsole und Webhook.

Ein `reload`-Befehl zeigt dir Validierungsfehler direkt an, statt still die alten Werte zu behalten.

## Embed-Felder

Viele Module erlauben frei gestaltbare Embeds (Begrüßung, Panels, Level-up …). In den Modulseiten steht dafür nur der Pfad, z. B. `join.embed`. Diese Unterfelder gibt es:

| Feld | Bedeutung | Grenze |
|---|---|---|
| `title` | Titel | 256 Zeichen |
| `description` | Haupttext | 4096 Zeichen |
| `color` | Farbe als `"#5865F2"` oder Zahl | – |
| `url` | Link des Titels (nur `http(s)://`) | – |
| `thumbnail` | kleines Bild oben rechts (URL) | – |
| `image` | großes Bild unten (URL) | – |
| `author.name` | Autorzeile | 256 Zeichen |
| `author.iconUrl` | Icon neben dem Autor (URL) | – |
| `author.url` | Link der Autorzeile (nur `http(s)://`) | – |
| `footer.text` | Fußzeile | 2048 Zeichen |
| `footer.iconUrl` | Icon in der Fußzeile (URL) | – |
| `fields[].name` | Feldname | 256 Zeichen, max. 25 Felder |
| `fields[].value` | Feldinhalt | 1024 Zeichen |
| `fields[].inline` | nebeneinander anzeigen (`true`/`false`) | – |
| `timestamp` | aktuellen Zeitstempel anzeigen (`true`/`false`) | – |

Bild-URLs werden nach dem Ersetzen der Platzhalter nur übernommen, wenn sie mit `http://` oder `https://` beginnen – so funktioniert z. B. `thumbnail: "%user_avatar%"`.

### Platzhalter

In Texten und URLs kannst du Platzhalter in Prozentzeichen verwenden:

| Platzhalter | Wird zu |
|---|---|
| `%user%`, `%user_name%`, `%user_tag%` | Benutzername |
| `%user_mention%` | Erwähnung `@Nutzer` |
| `%user_id%` | Nutzer-ID |
| `%user_avatar%` | Avatar-URL |
| `%user_created_date%` | Konto erstellt am (Discord-Zeitstempel) |
| `%member_joined_date%` | Server beigetreten am |
| `%member_nickname%` | Server-Spitzname (sonst Benutzername) |
| `%guild_name%` | Servername |
| `%guild_id%` | Server-ID |
| `%guild_icon%` | Server-Icon-URL |
| `%guild_members%` | Mitgliederzahl |
| `%guild_owner_id%` | ID des Server-Inhabers |
| `%guild_created_date%` | Server erstellt am |
| `%now_date%` | Jetzt (Datum/Uhrzeit) |
| `%now_relative%` | Jetzt (relativ, „vor wenigen Sekunden“) |

Manche Module bringen eigene Platzhalter mit (z. B. Level, Ticket-Nummer) – die stehen auf der jeweiligen Modulseite. Unbekannte Platzhalter bleiben unverändert stehen.

## Umgebungsvariablen

Grumpy liest beim Start eine `.env` im Arbeitsverzeichnis (falls vorhanden). Umgebungsvariablen haben Vorrang vor der Datei – so bleiben Geheimnisse aus der YAML heraus.

| Variable | Standard | Bedeutung |
|---|---|---|
| `DISCORD_TOKEN` | – | Überschreibt `token` |
| `GUILD_ID` | – | Überschreibt `guildId` |
| `CONFIG_DIR` | `configs` | Ordner für `config.yml` und `modules/` |
| `DATABASE_PROVIDER` | `sqlite` | Datenbank-Backend. Diese Version unterstützt zur Laufzeit nur `sqlite`. |
| `DATABASE_URL` | `file:./grumpy.db` | Pfad der SQLite-Datei (das Pelican-Egg setzt `file:./database.sqlite`) |
| `NODE_ENV` | – | `development` = ausführlichere Logs und Warnungen bei fehlenden Übersetzungen; `production` für den Betrieb |
| `DASHBOARD_CLIENT_ID` | – | Überschreibt `dashboard.clientId` |
| `DASHBOARD_CLIENT_SECRET` | – | Überschreibt `dashboard.clientSecret` |
| `DASHBOARD_SESSION_SECRET` | – | Überschreibt `dashboard.sessionSecret` |
| `PELICAN_API_KEY` | – | Client-API-Schlüssel des Pelican-Panels für das [Minecraft-Modul](GrumpyMinecraft); überschreibt `pelican.apiKey` in `minecraft.yml` – aber nur, solange `pelican.url` auf das Panel aus `PELICAN_URL` zeigt |
| `PELICAN_URL` | Standard-Panel-Adresse | Panel, zu dem `PELICAN_API_KEY` gehört. Zeigt `pelican.url` in `minecraft.yml` auf ein anderes Panel, wird der Schlüssel aus der Umgebung nicht benutzt. |
| `FFMPEG_PATH` | mitgeliefertes ffmpeg | Pfad zu ffmpeg für das Radio. Leer = Grumpy nutzt das mitgelieferte `ffmpeg-static`. |

## Siehe auch

- [Ersteinrichtung](First-Setup)
- [Einstellungs-Editor im Dashboard](Dashboard-Settings)
- [Einstellungen per Befehl (`/settings`)](GrumpySettings)
- [Fehlersuche](Troubleshooting)
