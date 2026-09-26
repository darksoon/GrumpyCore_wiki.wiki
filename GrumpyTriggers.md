# Trigger (`triggers`)

> 🇬🇧 [English version](GrumpyTriggers-EN)

Automatische Antworten auf Stichwörter („Tags“): Schreibt jemand ein festgelegtes Wort oder einen Satz, antwortet Grumpy direkt auf die Nachricht – ganz ohne Befehl.

| | |
|---|---|
| Addon-Schalter | `addons.triggers` in `config.yml` |
| Einstellungen | keine YAML – alles in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Befehle & Trigger → Tab „Text-Trigger“ |
| Kanäle/Rollen aus config.yml | keine (Trigger reagieren nur im Hauptserver `guildId`) |

## Wofür

- Wiederkehrende Fragen im Chat automatisch beantworten („wie komme ich auf den server“ → IP und Anleitung).
- Stichwort-Hinweise, z. B. bei „modpack“ auf die Download-Seite verweisen.

Im Unterschied zu [Eigenen Befehlen](GrumpyCommands) muss niemand etwas eintippen – der Trigger reagiert auf normale Nachrichten.

## Einrichten

### Im Dashboard

**Inhalte & Automationen → Befehle & Trigger → Text-Trigger → Neuer Trigger**: Stichwort, „Auslösen bei“ (genau diesem Text / Text enthält Stichwort), Antwort-Art (Text oder Embed) und Antwort. Das Dashboard zeigt „x von 50 Triggern“.

![Eigene Befehle mit Text-, Embed- und Rollen-Befehl](images/dashboard/befehle-trigger.webp)

*Beispieldaten: Eigene Befehle mit Text-, Embed- und Rollen-Befehl*

### Per Befehl

```
/trigger add keyword:server ip match-type:contains type:text response:Unsere IP: play.example.net
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/trigger add keyword match-type type response` | Server verwalten | Legt einen Trigger an. `match-type`: `contains` oder `exact`; `type`: `text` oder `embed` (JSON). |
| `/trigger remove keyword` | Server verwalten | Löscht den Trigger (Autovervollständigung). |
| `/trigger list` | Alle | Listet alle Trigger. |
| `/trigger info keyword` | Alle | Details: Stichwort, Vergleich, Art, Antwort, Nutzungen. |

## Einstellungen

Keine YAML. Pro Trigger speichert Grumpy in der Datenbank: Stichwort, Vergleichsart, Antwort-Art, Antwort, Ersteller, Nutzungszähler und eine feste Abklingzeit.

| Regel | Wert |
|---|---|
| Max. Trigger pro Server | 50 |
| Stichwort | bis 200 Zeichen, ohne Groß-/Kleinschreibung, eindeutig |
| Antwort | bis 2000 Zeichen |
| Abklingzeit pro Trigger | 15 Sekunden (derselbe Trigger feuert nicht öfter) |
| `exact` | die ganze Nachricht muss dem Stichwort entsprechen |
| `contains` | das Stichwort kommt irgendwo in der Nachricht vor |
| Embed-JSON | nur `title`, `description` und `color` (Hex, z. B. `#5865F2`); mindestens Titel oder Text |

Text und Embed dürfen Platzhalter wie `%user_mention%` oder `%guild_name%` enthalten. Erwähnungen in Antworten pingen niemanden. Nachrichten von Bots lösen keine Trigger aus.

## Beispiele

### Szenario: IP-Frage im Chat

```
/trigger add keyword:ip match-type:contains type:embed response:{"title":"🎮 So kommst du drauf","description":"Adresse: play.example.net\nVersion: 1.21","color":"#57F287"}
```

### Szenario: Nur exakte Eingabe

`/trigger add keyword:!regeln match-type:exact type:text response:Die Regeln stehen in #regeln.` – reagiert nur, wenn die Nachricht genau `!regeln` lautet.

## Häufige Probleme

**Trigger reagiert nicht** – Abklingzeit (15 s) noch aktiv, oder die Nachricht kam aus einem anderen Server als dem Hauptserver. Bei `exact` muss die Nachricht komplett übereinstimmen.

**„Limit erreicht“** – 50 Trigger pro Server. Alte mit `/trigger remove` löschen.

**Embed wird abgelehnt** – Erlaubt sind nur `title`, `description`, `color`. Andere Felder (z. B. `footer`) führen zum Fehler.

**Trigger feuert zu oft** – `contains` mit sehr kurzem Stichwort („ip“ steckt auch in „Tipp“). Längeres Stichwort oder `exact` verwenden.

## Siehe auch

- [Eigene Befehle](GrumpyCommands)
- [Embed-Builder](GrumpyEmbed)
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
