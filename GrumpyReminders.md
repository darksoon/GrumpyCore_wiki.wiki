# Erinnerungen (`reminders`)

> 🇬🇧 [English version](GrumpyReminders-EN)

Persönliche Erinnerungen für jedes Mitglied: Grumpy schickt dir nach Ablauf der Zeit eine Direktnachricht.

| | |
|---|---|
| Addon-Schalter | `addons.reminders` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | nein (persönlicher Befehl, bewusst nicht im Dashboard) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

„Erinnere mich in 2 Stunden an den Server-Neustart“ – ohne externe App. Jedes Mitglied sieht und verwaltet nur seine eigenen Erinnerungen.

- Grumpy prüft alle **30 Sekunden**, ob Erinnerungen fällig sind.
- Zustellung per **DM**. Sind deine DMs zu (oder teilt Grumpy keinen Server mehr mit dir), postet Grumpy die Erinnerung stattdessen mit Erwähnung in dem Kanal, in dem du sie angelegt hast.
- Erinnerungen überstehen Bot-Neustarts (sie liegen in der Datenbank).

## Einrichten

### Im Dashboard

Nicht verfügbar – Erinnerungen sind persönlich und werden nur per Befehl angelegt. Du kannst das Modul aber unter **Module** ein- und ausschalten.

### Per Befehl

```
/remind add in:2h message:Server neu starten
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/remind add` | Alle | Legt eine Erinnerung an. Optionen: `in` (Dauer, z. B. `30m`, `2h`, `1d12h`, Pflicht, max. 1 Jahr), `message` (Text, max. 500 Zeichen, Pflicht). Antwort (nur für dich) mit ID `R-…` und Zeitpunkt. |
| `/remind list` | Alle | Zeigt deine offenen Erinnerungen mit ID `R-…`, Zeitpunkt und Textanfang (nur für dich). |
| `/remind cancel` | Alle (nur eigene) | Löscht deine Erinnerung mit der angegebenen `id` (Zahl ohne `R-`). |

Zeitangaben: Zahl + Einheit `s`, `m`, `h`, `d`, kombinierbar. Eine reine Zahl zählt als Minuten.

## Einstellungen

Keine YAML-Datei. Pro Erinnerung speichert Grumpy: Nutzer, Server, Ursprungskanal (für den Fallback), Text und Fälligkeitszeitpunkt.

Grenzen: höchstens **25 offene Erinnerungen pro Nutzer**, Text max. 500 Zeichen, Dauer max. 1 Jahr.

## Beispiele

### Szenario: Event nicht verpassen

1. `/remind add in:1d message:Community-Abend um 20 Uhr!`
2. Morgen um die gleiche Zeit kommt die DM von Grumpy.
3. Doch nicht nötig? `/remind list` → `R-17` → `/remind cancel id:17`.

## Häufige Probleme

**Keine DM bekommen** – Deine DMs für diesen Server sind zu. Dann steht die Erinnerung mit Erwähnung im Ursprungskanal. Ist auch der gelöscht, geht sie verloren (Log-Eintrag `[reminders]`).

**„Ungültige Dauer“ / „zu lang“** – Format prüfen (`1h30m`, nicht `1,5 Stunden`); mehr als ein Jahr ist nicht erlaubt.

**Limit erreicht** – 25 offene Erinnerungen pro Person. Alte mit `/remind cancel` löschen.

## Siehe auch

- [Ankündigungen](GrumpyAnnouncements) – geplante Nachrichten für alle
- [Befehlsübersicht](Command-Reference)
