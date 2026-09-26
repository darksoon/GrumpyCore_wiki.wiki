# Sprachkanäle (`voice`)

> 🇬🇧 [English version](GrumpyVoice-EN)

„Join-to-Create“: Wer einen Lobby-Sprachkanal betritt, bekommt sofort einen eigenen Sprachkanal und wird hineinverschoben. Der Besitzer steuert ihn per `/voice` oder über ein Button-Panel im Kanal-Chat. Leere Kanäle räumt Grumpy automatisch weg.

| | |
|---|---|
| Addon-Schalter | `addons.voice` in `config.yml` |
| Einstellungen | `configs/modules/voice.yml` (im Dashboard: Module → Sprachkanäle) |
| Dashboard | nur Einstellungen – die Kanalsteuerung ist persönlich und läuft über `/voice` bzw. das Panel |
| Kanäle/Rollen aus config.yml | `channels.voice-lobby` (Fallback für den Lobby-Kanal) |

## Wofür

- Keine Dauer-Kanäle „Gaming 1–10“ mehr: Jeder bekommt bei Bedarf einen eigenen Raum.
- Der Besitzer kann sperren, ein Limit setzen, umbenennen, Leute rauswerfen oder vertrauen.
- Ist der Besitzer weg, kann jemand anderes im Kanal ihn übernehmen.

Funktioniert auf dem Hauptserver (`guildId`).

### Ablauf

1. Mitglied betritt den Lobby-Kanal.
2. Grumpy erstellt einen Sprachkanal mit dem Namen aus `nameTemplate`, dem Standard-Limit und der Standard-Bitrate – in `categoryId`, sonst in der Kategorie der Lobby.
3. Das Mitglied wird verschoben und ist **Besitzer**.
4. Ist `panelEnabled` an, postet Grumpy im Text-Chat des Kanals ein Panel mit den Buttons **Sperren**, **Entsperren**, **Limit**, **Umbenennen** und **Übernehmen**.
5. Ist der Kanal leer, löscht Grumpy ihn nach `emptyDeleteSeconds` Sekunden. Kommt vorher jemand zurück, bleibt er bestehen.

Hat jemand schon `maxChannelsPerUser` eigene Kanäle, wird er beim Betreten der Lobby in seinen bestehenden Kanal verschoben statt einen neuen zu bekommen. Nach einem Bot-Neustart räumt Grumpy verwaiste und leere Kanäle auf.

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen**: Lobby-Kanal unter **Voice-Lobby** (`channels.voice-lobby`) setzen – oder direkt im Modul.
2. **Module → Sprachkanäle**: Kategorie, Kanalname, Limit, Bitrate, Löschverzögerung und Panel einstellen.

### Per Befehl

1. Einen Sprachkanal „➕ Kanal erstellen“ anlegen und seine ID als `lobbyChannelId` in `configs/modules/voice.yml` eintragen (oder `/settings channel` für `voice-lobby` nutzen, siehe [Einstellungen](GrumpySettings)).
2. `/voice reload` ausführen.

> Grumpy braucht in der Kategorie „Kanäle verwalten“, „Mitglieder verschieben“ und „Verbinden“. Setze `categoryId`, damit neue Kanäle die Rechte der Kategorie erben – sonst landen sie ohne Kategorie ganz oben.

## Befehle

Alle Befehle außer `reload` funktionieren nur, wenn du **in einem von Grumpy erstellten Sprachkanal** bist.

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/voice rename name` | Kanal-Besitzer | Benennt den Kanal um (1–100 Zeichen). Wegen Discords Limit (2 Umbenennungen pro 10 Minuten) gilt ein Cooldown von 5 Minuten. |
| `/voice lock` | Kanal-Besitzer | Sperrt den Kanal – nur noch vertraute Nutzer können beitreten. |
| `/voice unlock` | Kanal-Besitzer | Entsperrt den Kanal – jeder kann beitreten. |
| `/voice limit count` | Kanal-Besitzer | Setzt das Nutzerlimit (0 = unbegrenzt, max. 99). |
| `/voice kick user` | Kanal-Besitzer | Wirft jemanden aus dem Kanal. |
| `/voice trust user` | Kanal-Besitzer | Erlaubt jemandem den Beitritt auch bei gesperrtem Kanal (keine Bots). |
| `/voice untrust user` | Kanal-Besitzer | Nimmt das Vertrauen wieder weg. |
| `/voice transfer user` | Kanal-Besitzer | Überträgt den Besitz an jemanden, der im Kanal ist (keine Bots). |
| `/voice claim` | Mitglied im Kanal | Übernimmt den Besitz – nur wenn der bisherige Besitzer nicht mehr im Kanal ist. |
| `/voice info` | Mitglied im Kanal | Zeigt Besitzer, Mitglieder, Limit, Sperre, Bitrate und vertraute Nutzer. |
| `/voice reload` | Server verwalten | Liest `voice.yml` neu ein. |

Die Panel-Buttons machen dasselbe wie `/voice lock`, `/voice unlock`, `/voice limit`, `/voice rename` (je mit kleinem Formular) und `/voice claim`.

## Einstellungen

Datei: `configs/modules/voice.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Join-to-Create aktiv. |
| `lobbyChannelId` | `"0"` | Lobby-Kanal: Wer ihn betritt, bekommt einen eigenen Kanal. `0` = `channels.voice-lobby` aus `config.yml`. |
| `categoryId` | `"0"` | Kategorie für neue Kanäle. `0` = Kategorie des Lobby-Kanals. |
| `nameTemplate` | `🎮 %user%` | Kanalname, max. 80 Zeichen. Platzhalter: `%user%` (Nutzername), `%user_id%`. |
| `defaultLimit` | `0` | Standard-Nutzerlimit. 0 = unbegrenzt, max. 99. |
| `emptyDeleteSeconds` | `30` | Leeren Kanal löschen nach (Sekunden), 5–600. |
| `maxChannelsPerUser` | `1` | Kanäle pro Person gleichzeitig, 1–5. |
| `defaultBitrate` | `64` | **Standard-Bitrate (kbit/s)**, 8–384. Wird auf das Maximum der Server-Boost-Stufe begrenzt (ohne Boost max. 96). |
| `panelEnabled` | `true` | Steuer-Panel mit Buttons im Kanal-Chat posten. |

## Beispiele

### Szenario: Squad-Kanäle für ein Spiel

```yaml
lobbyChannelId: "888888888888888888"   # „➕ Squad erstellen“
categoryId: "999999999999999999"       # Kategorie „Squads“
nameTemplate: "⚔️ Squad von %user%"
defaultLimit: 4
emptyDeleteSeconds: 60
```

### Szenario: Privates Gespräch

1. Lobby betreten → eigener Kanal.
2. `/voice trust user:@Freund`, dann `/voice lock`.
3. Nur dein Freund kann noch beitreten.

### Szenario: Besitzer ist gegangen

Der Besitzer hat den Kanal verlassen, die Runde spielt weiter. Jemand im Kanal klickt **Übernehmen** (oder `/voice claim`) und kann den Kanal wieder steuern.

## Häufige Probleme

**Beim Betreten der Lobby passiert nichts** – Lobby-ID falsch (weder `lobbyChannelId` noch `channels.voice-lobby` gesetzt) oder Grumpy fehlen „Kanäle verwalten“ / „Mitglieder verschieben“ in der Kategorie.

**„Das ist kein verwalteter Voice-Channel“** – `/voice` wirkt nur in Kanälen, die Grumpy selbst erstellt hat.

**„Nur der Channel-Besitzer kann diesen Befehl nutzen“** – Besitzer fragen, oder `/voice claim`, sobald er den Kanal verlassen hat.

**Umbenennen hängt oder meldet Cooldown** – Discord erlaubt nur 2 Umbenennungen pro 10 Minuten. Grumpy wartet 5 Minuten zwischen Umbenennungen; hängt Discord trotzdem, wird die Umbenennung nachgeholt.

**Neue Kanäle landen ganz oben ohne Kategorie** – Weder `categoryId` gesetzt noch hat die Lobby eine Kategorie.

## Siehe auch

- [Radio](GrumpyMusic)
- [Level & XP](GrumpyLeveling) – Voice-XP
- [Konfiguration](Configuration)
- [Befehlsübersicht](Command-Reference)
