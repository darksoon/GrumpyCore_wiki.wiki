# Minecraft (`minecraft`)

> 🇬🇧 [English version](GrumpyMinecraft-EN)

Serverstatus deiner Minecraft-Server direkt in Discord: `/mc status`, automatische Start-/Stopp-/Neustart-Meldungen, ein sich selbst aktualisierendes Live-Status-Embed und ein Zähler „Minecraft-Spieler gesamt“.

| | |
|---|---|
| Addon-Schalter | `addons.minecraft` in `config.yml` |
| Einstellungen | `configs/modules/minecraft.yml` (im Dashboard: Module → Minecraft) |
| Dashboard | ja – Verwalten → Minecraft (Status, Start/Stopp/Neustart) und Module → Minecraft (Einstellungen) |
| Kanäle/Rollen aus config.yml | keine; Ankündigungs- und Live-Status-Kanal setzt du per `/mc setup` pro Server |
| Umgebungsvariable | `PELICAN_API_KEY`, `PELICAN_URL` (optional, siehe unten) |

## Wofür

- **Status abfragen:** Wer ist online, welche Version, welcher MOTD, wie ist der Ping?
- **Ankündigungen:** Grumpy meldet, wenn ein Server herunterfährt, offline geht, startet und wieder online ist.
- **Live-Status:** Ein Embed in einem Kanal, das alle Server mit Spielerzahl zeigt und sich selbst aktualisiert.
- **Zähler:** Mit dem [Server-Statistik](GrumpyServerstats)-Zählertyp `mc_players` zeigt ein Kanalname die Spieler aller Server zusammen („🎮 Minecraft: 12 online“).

### So erkennt Grumpy den Zustand

Grumpy pingt jeden Server regelmäßig per **Server-List-Ping** (das, was auch die Serverliste im Spiel macht) – ohne Zusatzsoftware auf dem Server.

- **Nur Ping (Standard):** Grumpy kennt nur „online“ und „offline“. Damit kurze Aussetzer keinen Fehlalarm auslösen, gilt ein Server erst nach `offlineThreshold` fehlgeschlagenen Pings als offline.
- **Mit Pelican-Panel:** Hinterlegst du einen **Client-API-Schlüssel** (`pacc_…`) und pro Server die `pelicanId`, fragt Grumpy zusätzlich das Panel. Dann erkennt er auch **„startet“** und **„fährt herunter“**, und im Dashboard gibt es Start/Stopp/Neustart-Knöpfe. Ein Application-Key (`papp_…`) liefert diesen Zustand **nicht**.

### Ein Neustart = eine Nachricht

Alle Meldungen eines Ausfalls landen in **einer** Discord-Nachricht, die fortlaufend bearbeitet wird: 🟠 fährt herunter → 🔴 offline → 🔄 wird neu gestartet → 🔄 nach dem Neustart wieder online (mit Auszeit). Ist der Server innerhalb von `restartWindowMinutes` wieder da, gilt das als Neustart. Dauert der Ausfall länger, beginnt die nächste Zustandsänderung eine neue Nachricht („ist wieder online“), statt eine weit oben vergrabene Nachricht zu bearbeiten. Die Meldung enthält, falls gesetzt, die öffentliche Adresse (`domain`) und die Version.

## Einrichten

### Im Dashboard

1. **Module → Minecraft** (nur im Hauptserver bearbeitbar, siehe [Einstellungen im Dashboard](Dashboard-Settings)).
2. Unter „Server“ je Server eintragen: Kennung, Anzeigename, Kurzname, interner Host und Port (wie Grumpy den Server erreicht), öffentliche Adresse, Farbe, optional Pelican-ID.
3. Optional „Panel-Adresse“ und „Client-API-Schlüssel (pacc_…)“ eintragen. Der Schlüssel wird nach dem Speichern nur maskiert angezeigt.
4. Bot neu starten, damit neue Server in der Auswahl von `/mc status` auftauchen und geänderte Intervalle greifen.
5. Ankündigungs- und Live-Status-Kanal per Befehl setzen (siehe unten).

![Minecraft-Seite mit Serverstatus, Spielern und Power-Knöpfen](images/dashboard/minecraft.webp)

*Beispieldaten: Minecraft-Seite mit Serverstatus, Spielern und Power-Knöpfen*

Die Seite **Verwalten → Minecraft** zeigt Status, Spieler, MOTD und Server-Icons. Details: [Minecraft im Dashboard](Dashboard-Minecraft).

### Per Befehl

1. Server in `configs/modules/minecraft.yml` eintragen (siehe [Einstellungen](#einstellungen)), Bot neu starten.
2. `/mc setup ankuendigungen kanal:#server-status` – Start/Stopp/Neustart-Meldungen.
3. `/mc setup livestatus kanal:#live-status` – selbst aktualisierendes Embed.
4. Optional: `/serverstats add` mit Typ „Minecraft players (all servers)“ für den Spielerzähler.

### Pelican-Schlüssel sicher hinterlegen

Am besten als Umgebungsvariable `PELICAN_API_KEY` (bei Pelican als Startvariable). Sie hat Vorrang vor `pelican.apiKey` in der YAML, so bleibt das Geheimnis aus der Datei. Der Schlüssel aus der Umgebung gilt nur für das Panel aus `PELICAN_URL` (ohne diese Variable: die Standard-Panel-Adresse); zeigt `pelican.url` woandershin, benutzt Grumpy ihn nicht.

Der Schlüssel ist an die Panel-Adresse gebunden:

- `pelican.url` muss eine `https://`-Adresse sein.
- Änderst du im Dashboard `pelican.url`, musst du den Schlüssel neu eingeben („Nach Änderung von pelican.url muss der Schlüssel neu eingegeben werden“) – der gespeicherte Schlüssel wird nie an eine neue Adresse mitgenommen.
- Den Block `pelican` (und die Minecraft-Einstellungen insgesamt) dürfen nur Administratoren und der Serverinhaber ändern. Erzeuge den Schlüssel im Panel unter **Konto → API-Schlüssel** mit einem Konto, das die Server sehen darf.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/mc status` | Alle | Übersicht aller Server (Status, Spieler, Summe). Mit Option `server` die Detailansicht eines Servers: MOTD, Version, Ping, Adresse, Spielerliste und Server-Icon. Ergebnisse werden 10 Sekunden zwischengespeichert. |
| `/mc setup ankuendigungen` | Server verwalten | Setzt den Kanal (`kanal`) für Start-/Stopp-/Neustart-Meldungen. Grumpy prüft vorher, ob er dort Kanal sehen, Nachrichten senden und Links einbetten darf. |
| `/mc setup livestatus` | Server verwalten | Postet das Live-Status-Embed in `kanal` und hält es aktuell. Beim Umzug in einen anderen Kanal wird die alte Nachricht gelöscht. |
| `/mc setup aus` | Server verwalten | Schaltet mit `was` die **Ankündigungen** oder den **Live-Status** ab. Beim Live-Status wird die Status-Nachricht entfernt. |

Wird ein eingestellter Kanal gelöscht, schaltet Grumpy die jeweilige Funktion für diesen Server von selbst ab.

## Einstellungen

Datei `configs/modules/minecraft.yml`:

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Minecraft-Modul aktiv. Aus oder ohne Server läuft keine Abfrage. |
| `pollIntervalSeconds` | `15` | Abfrage-Intervall (Sekunden), 5–600: wie oft Ping und Panel abgefragt werden |
| `liveStatusIntervalSeconds` | `60` | Live-Embed aktualisieren (Sekunden), 30–3600; bearbeitet wird nur bei Änderungen |
| `offlineThreshold` | `2` | Fehlversuche bis „offline“ (1–10) – schützt vor Fehlalarmen bei kurzen Aussetzern |
| `restartWindowMinutes` | `20` | Neustart-Fenster (Minuten), 1–240: Ist ein Server so schnell wieder da, gilt es als Neustart und alles landet in einer Nachricht |
| `pingTimeoutMs` | `5000` | **Ping-Timeout (Millisekunden)**, 500–30000 – so lange wartet Grumpy, bevor ein Server als „antwortet nicht“ gilt |
| `pelican.url` | Panel-Adresse aus der Vorlage | Panel-Adresse (Basis-URL deines Pelican-Panels), nur `https://` |
| `pelican.apiKey` | leer | Client-API-Schlüssel (`pacc_…`) – für „startet/fährt herunter“ und Start/Stopp im Dashboard. Besser über `PELICAN_API_KEY` setzen. |
| `servers[].id` | – | Kennung: 1–32 Zeichen, Buchstaben/Ziffern/`-`/`_`; Auswahlwert bei `/mc status` |
| `servers[].name` | – | Anzeigename (max. 64 Zeichen) |
| `servers[].short` | – | Kurzname (max. 16 Zeichen) für kompakte Anzeigen wie das Live-Embed |
| `servers[].host` | – | Interner Host, über den Grumpy den Server anpingt: nur Hostname oder IP. Loopback (`localhost`, `127.x`), `0.0.0.0` sowie Link-Local-/Metadaten-Adressen sind nicht erlaubt; Adressen im Docker-Netz schon |
| `servers[].port` | – | Interner Port (1–65535) |
| `servers[].domain` | leer | Öffentliche Adresse für Spieler, erscheint in Status und Meldungen |
| `servers[].color` | `#2ecc71` | Farbe des Embeds (Hex `#rrggbb`) |
| `servers[].pelicanId` | leer | Pelican-Kurz-ID (die ersten 8 Zeichen der Server-UUID); nötig für Panel-Zustand und Start/Stopp |

Maximal 20 Server. Beim ersten Start legt Grumpy die Datei mit Beispielservern an – ersetze sie durch deine eigenen.

Beispiel:

```yaml
enabled: true
pollIntervalSeconds: 15
liveStatusIntervalSeconds: 60
offlineThreshold: 2
restartWindowMinutes: 20
pingTimeoutMs: 5000
pelican:
  url: "https://panel.example.org"
  apiKey: ""            # lieber Env PELICAN_API_KEY
servers:
  - id: survival
    name: "Survival"
    short: "SURV"
    host: "mc.example.org"
    port: 25565
    domain: "play.example.org"
    color: "#2ecc71"
    pelicanId: "1a2b3c4d"
```

Pro Discord-Server in der Datenbank: Ankündigungskanal, Live-Status-Kanal und die ID der Live-Status-Nachricht.

## Beispiele

### Szenario: Nächtlicher Neustart ohne Kanal-Spam

Mit Pelican-Schlüssel und `restartWindowMinutes: 20` erzeugt ein Neustart um 4 Uhr **eine** Nachricht, die sich von „fährt herunter“ über „wird neu gestartet“ zu „ist nach dem Neustart wieder online · Auszeit 3 min“ ändert.

### Szenario: Statuskanal für Spieler

1. Kanal `#server-status`, in dem nur Grumpy schreiben darf.
2. `/mc setup livestatus kanal:#server-status`
3. Das Embed zeigt „x/y Server online · n Spieler“ und je Server die Spielerzahl; es aktualisiert sich jede Minute, wenn sich etwas ändert.

## Häufige Probleme

**„Es sind keine Minecraft-Server eingerichtet“** – `servers` ist leer. Server eintragen und Bot neu starten.

**Neuer Server fehlt in der Auswahl von `/mc status`** – Die Auswahl wird beim Start registriert. Bot neu starten.

**Nur online/offline, nie „startet“** – Kein oder falscher Schlüssel: Es muss ein **Client-Key `pacc_…`** sein, und der Server braucht eine `pelicanId`. Fehler stehen einmalig im Log (`[minecraft]`, z. B. HTTP 403). Hinweis: Eine IP-Beschränkung am Schlüssel kann scheitern, wenn das Panel hinter einem Proxy/CDN steht und dort eine andere IP ankommt.

**Server wird als offline gemeldet, läuft aber** – Grumpy erreicht `host`/`port` nicht (Firewall, falsches Netz, Query/Status deaktiviert). `pingTimeoutMs` erhöhen oder Host/Port prüfen.

**„Mir fehlen in #kanal Rechte“** – Grumpy braucht dort Kanal sehen, Nachrichten senden und Links einbetten.

**Doppelte Start/Stopp-Meldungen** – Ein anderes Tool meldet parallel. Nach `/mc setup ankuendigungen` das andere abschalten.

## Siehe auch

- [Minecraft im Dashboard](Dashboard-Minecraft)
- [Server-Statistik](GrumpyServerstats) (Zähler `mc_players`)
- [Konfiguration](Configuration)
