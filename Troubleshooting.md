# Fehlersuche

> 🇬🇧 [English version](Troubleshooting-EN)

Häufige Probleme aus dem echten Betrieb – mit Ursache und Lösung. Modulspezifische Probleme stehen zusätzlich auf der jeweiligen Modulseite unter „Häufige Probleme“.

**Erster Blick bei jedem Problem:** Konsole bzw. `logs/latest.log`, dann `/botstatus`.

## Start & Verbindung

**Der Bot beendet sich beim allerersten Start sofort.**
Gewollt. Ohne `configs/config.yml` schreibt Grumpy eine Vorlage und beendet sich mit Exit-Code 0 (damit Pelican/Docker nicht endlos neu starten). Token, `guildId` und IDs eintragen, dann neu starten. → [Ersteinrichtung](First-Setup)

**`[config] ❌ Invalid configs/config.yml` beim Start.**
Die Meldung nennt Pfad und Problem, z. B. `token: Bot token required` oder `guildId must be a Discord snowflake`. Häufig: Anführungszeichen vergessen, Tabs statt Leerzeichen, ein Abschnitt als Liste statt als Schlüssel/Wert-Block. Fehlende Einträge ergänzt Auto-Heal selbst – kaputte Strukturen nicht.

**`DATABASE_PROVIDER="…" is not supported by this build`.**
Diese Version läuft nur mit SQLite. `DATABASE_PROVIDER=sqlite` setzen.

**Der Bot kommt nicht online / beendet sich nach einiger Zeit von selbst.**
Grumpy überwacht seine Discord-Verbindung. discord.js verbindet sich bei Störungen selbst neu. Ist der Bot aber **5 Minuten lang nicht wieder bereit**, oder häufen sich Netzwerkfehler (mehr als 10 in 10 Minuten), beendet sich Grumpy absichtlich mit Exit-Code 1 und meldet das an den Fehler-Webhook. Dein Supervisor (Pelican, Docker `--restart`, systemd, pm2) startet ihn dann frisch. **Ohne Supervisor bleibt er aus** – siehe [Installation](Installation).

**Sofortiges Beenden mit Close-Code 4004, 4010–4014.**
Diese Codes kann auch ein Neuverbinden nicht lösen:

| Code | Ursache | Lösung |
|---|---|---|
| 4004 | Token ungültig | Token im Developer Portal neu erzeugen und eintragen |
| 4013 | ungültige Intents | Grumpy-Version prüfen |
| 4014 | privilegierter Intent nicht erlaubt | Im Developer Portal **Server Members** und **Message Content Intent** einschalten |
| 4010–4012 | Sharding/API-Version | Grumpy-Version prüfen, ggf. aktualisieren |

**Setup-Status zeigt „Configured guild … not found“.**
Der Bot ist nicht auf dem Server aus `guildId` – mit dem Einladungslink einladen ([Ersteinrichtung](First-Setup)).

## Befehle & Module

**Slash-Befehle fehlen.**
- Das Modul ist unter `addons` abgeschaltet – oder wurde gerade eingeschaltet und der Bot noch nicht neu gestartet.
- Befehle werden **nur auf dem Server aus `guildId`** registriert. Auf anderen Servern gibt es keine Slash-Befehle.
- Viele Befehle sind in Discord standardmäßig nur für Mitglieder mit bestimmten Rechten sichtbar (z. B. „Server verwalten“). Unter *Servereinstellungen → Integrationen → Grumpy* kann das pro Rolle/Kanal angepasst sein. → [Rechtemodell](Permissions)
- Discord-Client neu laden (Strg+R), falls der Befehlscache hängt.

**Modul-Schalter umgelegt, aber nichts passiert.**
Modul-Schalter (`addons.*`) wirken erst **nach einem Neustart** – egal ob über die Datei, `/settings addon` oder das Dashboard. Kanal- und Rollen-IDs sowie Modul-Einstellungen gelten dagegen sofort.

**Meine Änderung in einer Modul-YAML wirkt nicht.**
Nach dem Bearbeiten der Datei den `reload`-Befehl des Moduls ausführen (z. B. `/mod reload`) oder neu starten. Meldet Grumpy ungültige Werte, fällt **nur das betroffene Feld** auf den Standard zurück; bei unlesbarer Datei liegt deine Version als `<modul>.broken.yml` daneben. → [Konfiguration](Configuration)

**Bot vergibt eine Rolle nicht / „Missing Permissions“.**
Die Bot-Rolle muss über der zu vergebenden Rolle stehen und „Rollen verwalten“ haben. Rollen mit gefährlichen Rechten vergibt Grumpy an manchen Stellen absichtlich nicht. → [Schutzfunktionen](Security)

## Dashboard

**Dashboard startet nicht.**
Die Konsole zeigt `[dashboard] enabled but not started: …` mit dem Grund – meist fehlen `clientId`/`clientSecret` (oder die Env-Variablen `DASHBOARD_CLIENT_ID`/`DASHBOARD_CLIENT_SECRET`). Bei `could not listen on …` ist der Port belegt oder nicht freigegeben.

**Login schlägt fehl („invalid redirect_uri“).**
Im Discord Developer Portal unter *OAuth2 → Redirects* muss exakt `<publicUrl>/auth/callback` stehen, und `dashboard.publicUrl` muss zur Adresse passen, unter der du das Dashboard aufrufst.

**Nach dem Login sehe ich meinen Server nicht / 403.**
Du brauchst auf dem Server Inhaber-, Administrator- oder „Server verwalten“-Rechte oder eine Rolle, der unter **Dashboard-Zugriff** Bereiche freigegeben wurden. Außerdem muss Grumpy selbst auf dem Server sein, und ist `dashboard.allowedGuildIds` gesetzt, muss der Server darin stehen. Rechte werden bei jeder Anfrage frisch geprüft. → [Dashboard](Dashboard)

**Login-Meldung „Du bist auf keinem Server, auf dem Grumpy läuft …“.**
Seit 2.1.1 bekommt nur eine Sitzung, wer mindestens einen (erlaubten) Server mit Grumpy teilt. Tritt dem Server bei oder prüfe `dashboard.allowedGuildIds`. → [Konfiguration](Configuration)

**Ich werde plötzlich abgemeldet.**
Eine Sitzung endet nach 7 Tagen oder nach **3 Tagen ohne Nutzung**. Pro Person gibt es höchstens **5** gleichzeitige Sitzungen – meldest du dich auf einem sechsten Gerät an, fliegt die am längsten unbenutzte raus. „Überall abmelden“ beendet alle auf einmal. → [Schutzfunktionen](Security)

**Einstellungen lassen sich nicht speichern oder sind ausgegraut.**
Modul-Einstellungen, Modul-Schalter und zentrale Kanäle/Rollen sind global und nur im Hauptserver (`guildId`) änderbar. Die Einstellungen eines Moduls hängen am Bereich dieses Moduls (z. B. Tickets → Bereich „Tickets“); Moderation, Willkommen und Minecraft dürfen nur Administratoren ändern. → [Einstellungen im Dashboard](Dashboard-Settings)

**Speichern meldet „Rolle nicht vergebbar (…)“ oder „Rolle nicht pingbar (…)“.**
Du hast eine Rolle eingetragen, die Grumpy später automatisch vergibt (z. B. Belohnungs-, Geburtstags-, Team- oder Verifizierungsrolle) oder anpingt. Solche Rollen darfst du nur eintragen, wenn du sie selbst vergeben bzw. pingen dürftest: unter deiner höchsten Rolle, ohne Team-Rechte (außer als Administrator), nicht erwähnbare Rollen nur mit „@everyone erwähnen“. → [Rechtemodell](Permissions)

**Dashboard-Seite bleibt nach einem Update weiß.**
Die Oberfläche wurde aktualisiert, der Bot aber nicht neu gestartet. Der Webserver kennt die neuen Asset-Dateinamen erst nach einem Neustart und liefert statt JavaScript/CSS die HTML-Seite aus. **Lösung:** Bot neu starten und die Asset-URLs aus `index.html` einzeln prüfen (Inhaltstyp und Größe, nicht nur Status 200). → [Update & Deploy](Update-and-Deploy)

**Unten links steht nur die Version, kein Commit.**
Am Bauort gab es kein `.git` und keine `BUILD_COMMIT`-Datei. Vor dem Build `git rev-parse --short HEAD > BUILD_COMMIT` schreiben und neu bauen. → [Update & Deploy](Update-and-Deploy)

**Speichern im Dashboard schlägt sporadisch fehl, oder deine IP wird gesperrt.**
Eine Web-Application-Firewall oder ein IPS vor dem Reverse-Proxy (z. B. breite OWASP-Regelsätze) kann die JSON-Anfragen des Dashboards für Angriffe halten und blockieren oder die Admin-IP bannen. Prüfe die Logs der Firewall und nimm die Dashboard-Domain gezielt von zu breiten Regeln aus – ohne pauschale IP-Ausnahmen.

**Reverse-Proxy startet nach Konfigurationsänderung nicht mehr.**
Manche Proxys (z. B. Caddy) starten nicht, wenn sie eine neu konfigurierte Log-Datei nicht anlegen dürfen – das legt dann alle Seiten hinter dem Proxy lahm. Log-Datei vorher anlegen und dem Proxy-Benutzer übergeben, Konfiguration vor dem Neuladen validieren.

**Rate-Limit / „Too many requests“.**
Login und API sind begrenzt. Kurz warten. Hinter einem Proxy muss `dashboard.trustProxy` den Proxy enthalten, damit die echte Client-IP zählt.

## Module mit externen Diensten

**Minecraft zeigt nur „online“/„offline“, nie „startet“ oder „fährt herunter“.**
Ohne Pelican-Schlüssel kennt Grumpy nur den Server-List-Ping. Für Zwischenzustände braucht es einen **Client-API-Schlüssel** des Panels (beginnt mit `pacc_`) in `PELICAN_API_KEY` oder `pelican.apiKey`. Ein Application-Key (`papp_…`) liefert keinen Live-Zustand. Liegt das Panel hinter einem CDN/Proxy, greift eine IP-Beschränkung am Schlüssel nicht, weil das Panel die Proxy-IP sieht. → [Minecraft](GrumpyMinecraft)

**Minecraft-Start/Stopp wird doppelt gemeldet.**
Neben Grumpy postet noch ein anderer Statusdienst (Skript, Plugin, zweiter Bot) in denselben Kanal. Nach `/mc setup ankuendigungen` den anderen Dienst abschalten.

**Twitch-Befehle antworten „nicht konfiguriert“.**
`twitchClientId` und `twitchClientSecret` in `config.yml` fehlen. Twitch erlaubt keinen Zugriff ohne App – kostenlos auf dev.twitch.tv anlegen. Im Setup-Status erscheint dann `twitch: 🟡 enabled (no credentials — inactive)`. → [Twitch](GrumpyTwitch)

**Radio bleibt stumm.**
Grumpy bringt ffmpeg selbst mit. Wenn du `FFMPEG_PATH` gesetzt hast, muss der Pfad stimmen. Außerdem braucht der Bot „Verbinden“ und „Sprechen“ im Sprachkanal. → [Radio](GrumpyMusic)

## Hilfe holen

Wenn nichts davon passt: `logs/latest.log` (ggf. mit `NODE_ENV=development`) und die Meldungen des Fehler-Webhooks ansehen. Details zu Logs: [Backups & Logs](Backups-and-Logs).

## Siehe auch

- [Update & Deploy](Update-and-Deploy)
- [Konfiguration](Configuration)
- [Rechtemodell](Permissions)
