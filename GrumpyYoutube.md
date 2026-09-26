# YouTube (`youtube`)

> 🇬🇧 [English version](GrumpyYoutube-EN)

Grumpy beobachtet YouTube-Kanäle und meldet neue Uploads automatisch in einem Discord-Kanal – optional mit Rollen-Ping. Kein API-Schlüssel nötig.

| | |
|---|---|
| Addon-Schalter | `addons.youtube` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Feeds → „YouTube“ (Bereich „Feeds“) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

„Neues Video!“-Meldungen für eigene oder befreundete Kanäle. Grumpy nutzt den öffentlichen Video-Feed von YouTube (`feeds/videos.xml`), deshalb brauchst du keinen Google-API-Key.

So arbeitet die Beobachtung:
- Alle **10 Minuten** werden alle beobachteten Kanäle abgefragt.
- Beim **ersten** Abruf merkt sich Grumpy nur die vorhandenen Videos und postet **nichts**. Erst danach hochgeladene Videos werden gemeldet.
- Pro Durchlauf höchstens **3 neue Videos** je Kanal, älteste zuerst.
- Das Embed zeigt den Videotitel mit Link, Veröffentlichungszeit und als Autor „YouTube“ bzw. deinen Anzeigenamen.
- Wird das neueste Video gelöscht oder privat gestellt, postet Grumpy **keine** älteren Videos erneut.
- **10 Fehlschläge am Stück** → Pause für **24 Stunden**, danach automatischer neuer Versuch.

## Einrichten

Du brauchst die **Kanal-ID** (beginnt mit `UC`, 24 Zeichen). Du findest sie auf YouTube unter Kanal → „Info“ → „Kanal teilen“ → „Kanal-ID kopieren“, oder in einer Adresse der Form `youtube.com/channel/UC…`. Handles wie `@name` funktionieren **nicht**.

### Im Dashboard

1. **Inhalte & Automationen → Feeds**, Abschnitt **YouTube**.
2. „YouTube-Kanal-ID (UC…) oder Kanal-Link“ eintragen (ein Link `youtube.com/channel/UC…` wird akzeptiert), optional „Anzeigename“, Zielkanal und Ping-Rolle wählen.
3. Bestehende Einträge kannst du dort ändern (Kanal, Ping-Rolle, Anzeigename) oder entfernen.

![Feeds für RSS, YouTube und Twitch](images/dashboard/feeds.webp)

*Beispieldaten: Feeds für RSS, YouTube und Twitch*

Das Dashboard prüft Kanalrechte (Grumpy und du müssen dort schreiben dürfen) und ob du die Ping-Rolle selbst erwähnen dürftest – beim Bearbeiten auch die bereits eingetragene, wenn du sie nicht änderst.

### Per Befehl

```
/youtube add channel-id:UCxxxxxxxxxxxxxxxxxxxxxx channel:#videos ping-role:@YouTube label:Hauptkanal
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/youtube add` | Server verwalten | Beobachtet einen Kanal. Optionen: `channel-id` (UC…, Pflicht; ein `youtube.com/channel/…`-Link geht auch), `channel` (Zielkanal, Standard: aktueller Kanal), `ping-role` (optional), `label` (Anzeigename, optional, max. 100 Zeichen). |
| `/youtube remove` | Server verwalten | Beendet die Beobachtung mit der angegebenen `id` (siehe `/youtube list`). |
| `/youtube list` | Server verwalten | Listet alle beobachteten Kanäle mit ID, Zielkanal, Anzeigename, Kanal-ID und Ping-Rolle. |

## Einstellungen

Keine YAML-Datei. Pro Beobachtung speichert Grumpy:

| Feld | Bedeutung |
|---|---|
| YouTube-Kanal-ID | `UC…`, 24 Zeichen |
| Anzeigename | optional, erscheint als Autor im Embed |
| Zielkanal | wohin Upload-Meldungen gehen |
| Ping-Rolle | optional |
| Gesehene Videos | intern, verhindert Doppelposts |
| Fehlschläge / pausiert seit | intern |

Grenzen: höchstens **10 YouTube-Kanäle pro Server**.

## Beispiele

### Szenario: Eigener Kanal mit Ping

1. Kanal-ID kopieren.
2. `/youtube add channel-id:UC… channel:#neue-videos ping-role:@Abonnenten label:MTW`
3. Beim nächsten Upload (Meldung spätestens ca. 10 Minuten nach Erscheinen im Feed) pingt Grumpy @Abonnenten.

## Häufige Probleme

**„Ungültige YouTube-Kanal-ID“** – Die ID muss mit `UC` beginnen und 24 Zeichen lang sein. `@handle`-Links oder Video-Links gehen nicht.

**Nach dem Hinzufügen kommt nichts** – Normal: Der erste Abruf legt nur die Grundlinie fest.

**Video kommt verspätet** – YouTube aktualisiert den öffentlichen Feed teils mit Verzögerung; dazu kommen bis zu 10 Minuten Abfrage-Intervall.

**Limit erreicht** – 10 Kanäle pro Server.

## Siehe auch

- [RSS](GrumpyRss) · [Twitch](GrumpyTwitch)
- [Inhalte & Automationen im Dashboard](Dashboard-Content)
