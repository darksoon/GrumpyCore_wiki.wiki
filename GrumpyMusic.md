# Radio (`music`)

> 🇬🇧 [English version](GrumpyMusic-EN)

Grumpy spielt Internet-Radio (Icecast/SHOUTcast-Streams) in einem Sprachkanal – entweder auf Zuruf per `/radio start` oder als **Dauerradio**, das fest in einem Kanal bleibt. Der laufende Sender erscheint als Status des Sprachkanals.

| | |
|---|---|
| Addon-Schalter | `addons.music` in `config.yml` |
| Einstellungen | `configs/modules/music.yml` (im Dashboard: Module → Radio) |
| Dashboard | ja – Mitglieder & Moderation → Radio (was läuft, Sender wechseln, Dauerradio, eigene Sender) |
| Kanäle/Rollen aus config.yml | `channels.radio` (Fallback für den Dauerradio-Kanal) |

## Wofür

- **Gemeinsam Musik hören** in einem Sprachkanal, ohne Musik-Bot mit Warteschlange.
- **Hintergrundmusik** in einer Lounge, die von allein läuft.

Es gibt zwei Betriebsarten:

| Modus | Start | Verhalten bei leerem Kanal |
|---|---|---|
| **Gestartet per /radio** (interaktiv) | `/radio start` aus einem Sprachkanal | Grumpy verlässt den Kanal nach `autoLeaveSeconds`. |
| **Dauerradio** (passiv) | `/radio passive enable` oder Dashboard | Grumpy bleibt im Kanal und pausiert (`passive.pauseWhenEmpty`), sobald jemand kommt, läuft es weiter. |

Grumpy kann pro Server nur in **einem** Kanal gleichzeitig spielen.

**Wiederverbindung:** Bricht der Stream ab oder verliert Grumpy die Sprachverbindung, startet er das Dauerradio selbst neu – mit wachsendem Abstand (5 s, 15 s, 1 min, 5 min, danach alle 10 min), bis es klappt. Nach einem Bot-Neustart läuft das Dauerradio automatisch wieder an.

**Kanalstatus:** Grumpy setzt den Status des Sprachkanals auf den laufenden Sender. Dafür braucht er das Recht „Sprachkanalstatus festlegen“; fehlt es, spielt das Radio trotzdem.

## Einrichten

### Im Dashboard

1. **Module → Radio**: Standard-Lautstärke und Auto-Leave einstellen; die Sender (Presets) stehen hier auch. Nur auf dem Hauptserver bearbeitbar.
2. **Eigene Sender** legst du am einfachsten unter **Mitglieder & Moderation → Radio → Sender** an – mit Formular und **Stream testen** (Details: [Dashboard: Mitglieder & Moderation](Dashboard-Members#eigene-sender)). Neue Sender sind sofort in `/radio start`, `/radio list`, beim Dauerradio und beim Senderwechsel verfügbar.
3. **Mitglieder & Moderation → Radio**: Sieh, was gerade läuft (Sender, Kanal, Hörer, Zustand), **Sender wechseln** oder das **Dauerradio** mit Sprachkanal und Sender **einrichten & starten** bzw. **abschalten**. Steuern darfst du dort mit „Server verwalten“. Beim **Sender wechseln** prüft Grumpy den neuen Sender vorher (Adresse auflösbar, kein internes Ziel, Server antwortet, es kommt Audio). Ist er nicht erreichbar, läuft der bisherige Sender weiter und du bekommst eine Meldung wie „**TechnoBase.FM** ist gerade nicht erreichbar: die Stream-Adresse existiert nicht mehr (Sender eingestellt oder umgezogen?). Der bisherige Sender läuft weiter.“

![Radio: laufender Sender, Dauerradio und Senderliste](images/dashboard/radio.webp)

*Beispieldaten: Radio: laufender Sender, Dauerradio und Senderliste*

![Sender bearbeiten mit erfolgreichem „Stream testen“](images/dashboard/radio-sender-test.webp)

*Beispieldaten: Sender bearbeiten mit erfolgreichem „Stream testen“*

Ein interaktives Radio *starten* geht nur per `/radio start`, weil Grumpy dafür deinen aktuellen Sprachkanal braucht.

### Per Befehl

- Interaktiv: In einen Sprachkanal gehen und `/radio start station:technobase` ausführen.
- Dauerradio: `/radio passive enable channel:#lounge station:technobase`. Die Einstellung wird in `music.yml` gespeichert und bleibt über Neustarts erhalten.

> Grumpy braucht im Sprachkanal „Kanal ansehen“, „Verbinden“ und „Sprechen“. Stage-Kanäle werden nicht unterstützt.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/radio start station` | Alle (in einem Sprachkanal) | Startet den Sender in deinem Sprachkanal. Läuft Grumpy schon in einem anderen Kanal, darf nur „Server verwalten“ ihn herüberholen. |
| `/radio stop` | Hörer im selben Kanal oder Server verwalten | Stoppt das Radio. Das **Dauerradio** darf nur „Server verwalten“ stoppen. |
| `/radio info` | Alle | Zeigt den laufenden Sender. |
| `/radio list` | Alle | Listet alle Sender mit ID und Beschreibung. |
| `/radio reload` | Server verwalten | Liest `music.yml` neu ein. |
| `/radio passive enable channel station` | Server verwalten | Richtet das Dauerradio in einem Sprachkanal ein, speichert es in `music.yml` und startet es. Eine laufende interaktive Session wird dabei beendet. |
| `/radio passive disable` | Server verwalten | Schaltet das Dauerradio ab (auch in `music.yml`). |
| `/radio passive status` | Server verwalten | Zeigt, ob das Dauerradio aktiv ist, Zustand (spielt, pausiert, puffert, wartet), Kanal, Sender und Pause-Verhalten. |

Die Sender-ID wählst du per Autovervollständigung.

## Einstellungen

Datei: `configs/modules/music.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Radio aktiv. |
| `autoLeaveSeconds` | `60` | Verlassen bei Leere nach (Sekunden), 10–3600. Nur für interaktives Radio; das Dauerradio pausiert stattdessen. |
| `defaultVolume` | `80` | Standard-Lautstärke, 0–200 (100 = Original). |
| `presets[].id` | – | Sender-ID für `/radio start`, max. 32 Zeichen, wird kleingeschrieben und muss eindeutig sein. |
| `presets[].label` | – | Sendername (Anzeige). |
| `presets[].url` | – | **Stream-URL**: direkter Audio-Link (Icecast/SHOUTcast, `http(s)://`), keine Webseite. Neue oder geänderte URLs prüft das Dashboard beim Speichern: keine Zugangsdaten, keine internen oder nicht auflösbaren Adressen. Einfacher geht es auf der Radio-Seite mit „Sender hinzufügen“ und Stream-Test. |
| `presets[].description` | `""` | Kurzbeschreibung, max. 100 Zeichen. |
| `presets[].color` | `#5865F2` | Farbe des Embeds, `#RRGGBB`. |
| `passive.enabled` | `false` | Dauerradio aktiv. |
| `passive.channelId` | `"0"` | Voice-Kanal für das Dauerradio. `0` = `channels.radio` aus `config.yml`. |
| `passive.stationId` | `technobase` | Sender (Preset-ID) für das Dauerradio. |
| `passive.pauseWhenEmpty` | `true` | Pausieren, wenn niemand zuhört. Aus = Stream läuft durch. |

Es muss mindestens ein Sender eingetragen sein. Mitgeliefert werden vier Sender:

| ID | Sender | Stil |
|---|---|---|
| `technobase` | TechnoBase.FM | Hands Up & Dance |
| `hardbase` | HardBase.FM | Hardstyle / Hardcore |
| `housetime` | HouseTime.FM | House |
| `trancebase` | TranceBase.FM | Trance |

Seit 2.2.1 fehlen ClubTime.FM, CoreTime.FM und ReplayFM in der Vorlage – ihre Stream-Adressen existieren nicht mehr bzw. gehören inzwischen Dritten. Stehen sie in einer älteren `music.yml` noch drin, bleiben sie dort, bis du sie entfernst (am einfachsten auf der Radio-Seite mit dem Papierkorb).

## Beispiele

### Szenario: Eigenen Sender ergänzen

```yaml
presets:
  - id: lofi
    label: "Lo-Fi Radio"
    url: "https://example.com/stream.mp3"
    description: "Zum Lernen und Chillen"
    color: "#8E7CC3"
```

Danach `/radio reload` oder im Dashboard speichern – der Sender erscheint in `/radio list`. Ohne YAML geht es im Dashboard unter **Mitglieder & Moderation → Radio → Sender hinzufügen**: Name, Stream-URL und Beschreibung eintragen, **Stream testen**, speichern.

### Szenario: Lounge mit Dauerradio

```
/radio passive enable channel:#🎵-lounge station:housetime
```

Grumpy sitzt dauerhaft in der Lounge, pausiert bei Leere und spielt weiter, sobald jemand reinkommt.

### Szenario: Party-Abend

Alle sind im Kanal „Party“: `/radio start station:hardbase`. Wenn alle gegangen sind, verlässt Grumpy den Kanal nach 60 Sekunden.

## Häufige Probleme

**„Du musst in einem Voice-Channel sein“** – `/radio start` erst ausführen, wenn du in einem Sprachkanal bist.

**„Bot ist bereits aktiv in …“** – Grumpy spielt schon woanders. Geh in diesen Kanal, oder jemand mit „Server verwalten“ holt ihn herüber bzw. schaltet das Dauerradio ab.

**Nur ein Admin kann das Dauerradio stoppen** – Absicht, damit einzelne Hörer es nicht abschalten.

**Kein Ton / Stream endet sofort** – Stream-URL prüfen (direkter Audio-Stream, keine Webseite). Grumpy braucht „Verbinden“ und „Sprechen“. Im Dashboard hilft **Stream testen**.

**„Sender nicht erreichbar – die Stream-Adresse existiert nicht mehr“** – Der Sender wurde eingestellt oder ist umgezogen, seine Adresse löst nicht mehr auf. Beim Senderwechsel läuft der bisherige Sender weiter. Lösung: im Dashboard unter **Radio → Sender** die URL ändern (neue Adresse beim Sender nachschlagen, **Stream testen**) oder den Sender löschen. Andere Gründe in der Meldung: „die Adresse zeigt auf ein internes Ziel und wird blockiert“, „der Stream-Server antwortet mit einem Fehler“, „unter der Adresse kommt kein Audio-Stream“ (z. B. Domain an Dritte verkauft, dort steht jetzt eine Webseite), „der Stream-Server antwortet nicht“.

**Kanalstatus zeigt nichts** – Grumpy fehlt „Sprachkanalstatus festlegen“. Das Radio läuft trotzdem.

**„Konnte music.yml nicht schreiben“** – Der Bot hat keine Schreibrechte auf `configs/modules/`.

## Siehe auch

- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Sprachkanäle](GrumpyVoice)
- [Konfiguration](Configuration)
- [Befehlsübersicht](Command-Reference)
