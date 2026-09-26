# Einrichtungsassistent

> 🇬🇧 [English version](Setup-Wizard-EN)

Seit **Version 2.4.0** musst du für die Ersteinrichtung keine Zeile in `config.yml` schreiben. Fehlen beim Start Bot-Token oder Server-ID, öffnet Grumpy zuerst eine **Einrichtungsseite im Browser**. Dort gibst du den Token ein, wählst deinen Server und richtest auf Wunsch das Dashboard ein. Danach startet der Bot direkt weiter, ohne Neustart.

Der klassische Weg bleibt genauso möglich: `configs/config.yml` ausfüllen (siehe [Ersteinrichtung](First-Setup)) und neu starten. Sind Token und Server-ID gesetzt, erscheint der Assistent gar nicht.

## Wann erscheint der Assistent?

| Situation | Was passiert |
|---|---|
| Keine `configs/config.yml` vorhanden | Vorlage wird angelegt, Assistent startet |
| Token oder `guildId` noch Platzhalter (`PASTE_YOUR_BOT_TOKEN_HERE`, `000…`) | Assistent startet |
| `DISCORD_TOKEN` gesetzt (Panel, `.env`), aber keine Server-ID | Assistent fragt nur nach dem Server |
| Token und Server-ID gesetzt | normaler Start, kein Assistent |
| `SETUP_WIZARD=false` | alter Ablauf: Vorlage schreiben, Bot beendet sich |

## So startest du ihn

Beim Start steht in der Konsole (Pelican-Konsole, `docker compose logs`, `journalctl -u grumpy`) ein Kasten wie dieser:

```text
════════════════════════════════════════════════════════════════
  Grumpy — first-time setup / Ersteinrichtung
  configs/config.yml has no bot token or server ID yet.

  Open in your browser / Im Browser öffnen:
     http://<server-address>:3100/setup
     (Docker: http://localhost:3100/setup — or through an SSH tunnel)
  Setup code: K7QM-4XTB

  Prefer the file? Fill in configs/config.yml and restart.
════════════════════════════════════════════════════════════════
```

Öffne die Adresse, `<server-address>` ist die IP oder der Name deines Servers. Der Port ist der Dashboard-Port (Standard `3100`, bei Pelican die Allocation des Servers).

| Installation | Adresse |
|---|---|
| Pelican | `http://<IP der Allocation>:<Port>/setup` |
| Docker (Beispiel-Compose, Port nur an `127.0.0.1`) | auf dem Server selbst `http://localhost:3100/setup`, von deinem PC per SSH-Tunnel: `ssh -L 3100:127.0.0.1:3100 user@server`, dann `http://localhost:3100/setup` |
| Nativ | `http://<server>:3100/setup`. Ist der Port per Firewall zu, nimm ebenfalls den SSH-Tunnel. |

> **Unverschlüsselt?** Die Setup-Seite läuft über einfaches HTTP. Gib Token und Secret nur im eigenen Netz oder über einen SSH-Tunnel ein. Die Seite weist selbst darauf hin, wenn die Verbindung nicht verschlüsselt ist.

## Die Schritte

**1. Zugang.** Gib den **Setup-Code** aus der Konsole ein. So kann niemand deinen Bot übernehmen, der zufällig die Seite erreicht. Fünf falsche Versuche sperren die Eingabe für eine Minute.

![Setup-Code eingeben](images/dashboard/setup-1-code.webp)

**2. Bot.** Die Seite erklärt, wie du im Developer Portal an den Token kommst. Nach „Token prüfen“ zeigt sie Namen und ID deines Bots und prüft die beiden benötigten **Intents** (Server Members, Message Content). Fehlen sie, schaltet **„Automatisch einschalten“** sie über die Discord-API ein. Klappt das nicht (etwa bei verifizierten Bots mit über 100 Servern), führt ein Link direkt zur richtigen Seite im Portal.

![Token prüfen und Intents einschalten](images/dashboard/setup-2-bot.webp)

**3. Server.** Du siehst alle Server, auf denen der Bot schon ist, und wählst deinen aus. Ist er noch auf keinem, lädt **„Bot einladen“** ihn mit allen Rechten ein, die die Module brauchen (ohne Administrator-Recht). Danach auf „Liste aktualisieren“ klicken.

![Server auswählen](images/dashboard/setup-3-server.webp)

**4. Dashboard.** Wähle die Sprache des Bots und ob du das [Web-Dashboard](Dashboard) willst (empfohlen: danach geht alles im Browser).

- **Client Secret:** im Portal unter *OAuth2 → Client Secret → Reset Secret*. Der Assistent prüft, ob es zu deinem Bot passt.
- **Adresse des Dashboards:** vorausgefüllt mit der Adresse, unter der du die Seite gerade geöffnet hast. Mit eigener Domain und Reverse-Proxy (siehe [Dashboard](Dashboard)) trägst du hier z. B. `https://dash.deine-domain.de` ein.
- Nach „Prüfen“ trägt der Assistent die Login-Adresse `<Adresse>/auth/callback` **automatisch bei Discord ein**. Geht das nicht, zeigt er die Adresse zum Kopieren und den Link zu *OAuth2 → Redirects*.
- Ein eigenes `sessionSecret` (Schlüssel für die Login-Cookies) wird automatisch erzeugt.

![Dashboard einrichten](images/dashboard/setup-4-dashboard.webp)

**5. Fertig.** Die Zusammenfassung zeigt alles noch einmal. **„Speichern & Bot starten“** schreibt `configs/config.yml` (nur für den Bot lesbar, Rechte `600`) und startet den Bot.

![Zusammenfassung](images/dashboard/setup-5-fertig.webp)

Läuft das Dashboard unter derselben Adresse wie der Assistent, wartet die Seite, bis der Bot online ist, und zeigt dann **„Dashboard öffnen“**. Dort stellst du Kanäle, Rollen und Module ein. Beim ersten Login brauchst du auf dem Server das Recht *Server verwalten*.

![Bot startet](images/dashboard/setup-6-gestartet.webp)

## Was genau geschrieben wird

| Schlüssel in `config.yml` | Wert |
|---|---|
| `token` | der geprüfte Token (entfällt, wenn er aus `DISCORD_TOKEN` kommt) |
| `guildId` | der gewählte Server (entfällt bei `GUILD_ID`) |
| `language` | `de` oder `en` |
| `channels.*`, `roles.*` | Platzhalter `CHANNEL_ID`/`ROLE_ID` werden geleert, damit das Dashboard leere Auswahlfelder zeigt |
| `dashboard.enabled`, `clientId`, `clientSecret`, `publicUrl`, `port` | nur mit Dashboard; `clientId` = ID deiner Anwendung |
| `dashboard.sessionSecret` | 64 zufällige Hex-Zeichen |

Kommentare und Reihenfolge der Datei bleiben erhalten. Alles lässt sich später ganz normal in der Datei, mit [`/settings`](GrumpySettings) oder im [Dashboard](Dashboard) ändern.

## Sicherheit

- Die Seite läuft **nur**, solange die Einrichtung fehlt. Nach dem Speichern ist sie weg, und auf dem Port läuft ab dann das Dashboard.
- Jeder Aufruf braucht den Setup-Code. Er steht nur in der Konsole bzw. im Log und ist bei jedem Start neu.
- Beim Speichern prüft der Bot alles noch einmal selbst: Token gültig, Intents an, Bot auf dem gewählten Server, Client Secret passend. Ein manipulierter Browser kann keine Schritte überspringen.
- Token und Secret werden nie zurück an den Browser geschickt und nicht geloggt.
- Die Seite erlaubt keine fremden Skripte (Content-Security-Policy mit Nonce) und lässt sich nicht einbetten.

## Fehlersuche

| Problem | Lösung |
|---|---|
| Seite lädt nicht | Port falsch oder von der Firewall gesperrt. Docker-Beispiel: nur `localhost`, also SSH-Tunnel nutzen. Pelican: Port der Allocation nehmen. |
| „Der Code stimmt nicht“ | Code aus dem **aktuellen** Start nehmen, er ändert sich bei jedem Neustart |
| „Zu viele Fehlversuche“ | eine Minute warten |
| „Discord kennt diesen Token nicht“ | im Portal *Bot → Reset Token*, neuen Token einfügen |
| Intents lassen sich nicht automatisch einschalten | im Portal unter *Bot → Privileged Gateway Intents* beide Schalter an, dann „Neu prüfen“ |
| Server fehlt in der Liste | Bot einladen, dann „Liste aktualisieren“ |
| „Client Secret passt nicht“ | Secret im Portal zurücksetzen und neu kopieren. Es gehört zur gleichen Anwendung wie der Token. |
| Login im Dashboard meldet *invalid redirect_uri* | Adresse aus Schritt 4 unter *OAuth2 → Redirects* eintragen |
| Assistent soll nie erscheinen | `SETUP_WIZARD=false` setzen, dann gilt der klassische Weg |

## Siehe auch

- [Installation](Installation) · [mit Docker](Installation-Docker) · [ohne Container](Installation-Native)
- [Ersteinrichtung (manuell)](First-Setup)
- [Dashboard](Dashboard)
- [Konfiguration](Configuration)
