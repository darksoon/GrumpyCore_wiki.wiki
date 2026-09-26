# Twitch (`twitch`)

> 🇬🇧 [English version](GrumpyTwitch-EN)

Grumpy meldet, sobald ein beobachteter Twitch-Streamer live geht – mit Titel, Spiel, Zuschauerzahl und Vorschaubild, optional mit Rollen-Ping.

| | |
|---|---|
| Addon-Schalter | `addons.twitch` in `config.yml` |
| Einstellungen | keine Modul-YAML; Zugangsdaten `twitchClientId` / `twitchClientSecret` in `config.yml`, Beobachtungen in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Feeds → „Twitch“ (Bereich „Feeds“) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

Live-Benachrichtigungen für Streamer deiner Community. Grumpy fragt die Twitch-API (Helix) alle **5 Minuten** ab.

- Pro Livestream gibt es **genau eine** Meldung. Kurze API-Aussetzer oder ein kurzer Verbindungsabbruch des Streamers lösen keine zweite Meldung mit Ping aus – ein Streamer gilt erst nach **zwei** Abfragen hintereinander ohne Stream als offline.
- Läuft der Stream schon, wenn du den Streamer hinzufügst, kommt die Meldung beim nächsten Abruf. Ein Bot-Neustart während eines Streams löst keine zweite Meldung aus, weil der Live-Status gespeichert ist.
- Das Embed enthält Streamtitel, Spiel, Zuschauer, Vorschaubild und Startzeit und verlinkt auf `twitch.tv/<name>`.

## Einrichten

### 1. Twitch-App anlegen (einmalig, Bot-Betreiber)

Twitch erlaubt keine anonyme Abfrage. Du brauchst eine kostenlose App:

1. <https://dev.twitch.tv/console/apps> → **Register Your Application**.
2. Name frei wählen, OAuth Redirect URL z. B. `http://localhost` (wird nicht benutzt), Kategorie beliebig.
3. **Client ID** und ein neues **Client Secret** kopieren.
4. In `configs/config.yml` eintragen und den Bot **neu starten**:

```yaml
twitchClientId: "deine-client-id"
twitchClientSecret: "dein-client-secret"
```

Ohne diese Werte bleibt das Modul untätig: Beobachtungen werden gespeichert, aber nicht geprüft. Beim Start zeigt das Log dann `twitch: enabled (no credentials — inactive)`. Das App-Token holt und erneuert Grumpy selbst.

### 2. Streamer hinzufügen – im Dashboard

1. **Inhalte & Automationen → Feeds**, Abschnitt **Twitch**.
2. „Twitch-Name oder Link“ eintragen (`twitch.tv/name` wird akzeptiert), Zielkanal und optional Ping-Rolle wählen.
3. Läuft ein Streamer gerade, zeigt die Liste **LIVE**. Fehlen die Zugangsdaten, weist dich das Dashboard nach dem Speichern darauf hin.

![Feeds für RSS, YouTube und Twitch](images/dashboard/feeds.webp)

*Beispieldaten: Feeds für RSS, YouTube und Twitch*

Das Dashboard prüft Kanalrechte und ob du die Ping-Rolle selbst erwähnen dürftest – beim Bearbeiten auch die bereits eingetragene, wenn du sie nicht änderst.

### 2. Streamer hinzufügen – per Befehl

```
/twitch add login:streamername channel:#live ping-role:@Stream
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/twitch add` | Server verwalten | Beobachtet einen Streamer. Optionen: `login` (Twitch-Name, 3–25 Zeichen; ein `twitch.tv/…`-Link geht auch, Pflicht), `channel` (Zielkanal, Standard: aktueller Kanal), `ping-role` (optional). Fehlen die Zugangsdaten, wird trotzdem gespeichert und ein Hinweis angezeigt. |
| `/twitch remove` | Server verwalten | Beendet die Beobachtung mit der angegebenen `id` (siehe `/twitch list`). |
| `/twitch list` | Server verwalten | Listet alle Beobachtungen mit ID, Name, Zielkanal, Ping-Rolle; 🔴 = gerade live. |

## Einstellungen

In `configs/config.yml`:

| Key | Standard | Bedeutung |
|---|---|---|
| `twitchClientId` | leer | Client ID deiner Twitch-App |
| `twitchClientSecret` | leer | Client Secret deiner Twitch-App (geheim halten) |

Pro Beobachtung in der Datenbank: Twitch-Name, Zielkanal, Ping-Rolle, Live-Status (intern).
Grenzen: höchstens **10 Streamer pro Server**.

## Beispiele

### Szenario: Community-Streamer ankündigen

1. Zugangsdaten eintragen, Bot neu starten.
2. Für jeden Streamer `/twitch add login:<name> channel:#live-jetzt`.
3. Geht jemand live, erscheint innerhalb von ca. 5 Minuten das Embed. Beim nächsten Stream kommt wieder genau eine Meldung.

## Häufige Probleme

**„Twitch ist noch nicht eingerichtet“** – `twitchClientId`/`twitchClientSecret` fehlen oder der Bot wurde danach nicht neu gestartet.

**„Ungültiger Twitch-Name“** – Erlaubt sind 3–25 Zeichen: Buchstaben, Ziffern, Unterstrich.

**Keine Meldung, obwohl live** – Prüfe Client ID/Secret (bei Tippfehlern oder zurückgezogenem Secret steht im Log eine Warnung `[twitch]`). Hat Grumpy im Zielkanal keine Schreibrechte, wird der Stream als live markiert, aber nicht gemeldet – Rechte korrigieren, der nächste Stream wird dann gemeldet.

**Limit erreicht** – 10 Streamer pro Server.

## Siehe auch

- [YouTube](GrumpyYoutube) · [RSS](GrumpyRss)
- [Konfiguration](Configuration)
- [Inhalte & Automationen im Dashboard](Dashboard-Content)
