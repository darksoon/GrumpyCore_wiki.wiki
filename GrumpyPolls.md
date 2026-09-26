# Umfragen (`polls`)

> 🇬🇧 [English version](GrumpyPolls-EN)

Umfragen mit 2 bis 10 Antworten, abgestimmt wird per Schaltfläche. Das Ergebnis aktualisiert sich live im Embed, am Ende gibt es ein Balkendiagramm.

| | |
|---|---|
| Addon-Schalter | `addons.polls` in `config.yml` |
| Einstellungen | `configs/modules/polls.yml` (im Dashboard: Module → Umfragen) |
| Dashboard | ja – Inhalte & Automationen → Inhalte erstellen → Tab „Umfragen“ |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Schnelle Abstimmungen im Kanal: Frage plus bis zu 10 Antworten.
- Jede Antwort ist eine Schaltfläche. Ein Klick gibt deine Stimme ab, ein Klick auf eine andere Antwort ändert sie, ein erneuter Klick auf dieselbe Antwort zieht sie zurück. Pro Mitglied zählt eine Stimme.
- Das Embed zeigt den Zwischenstand als Textbalken und aktualisiert sich bei jeder Stimme.
- Beim Ende (automatisch nach Ablauf oder manuell) werden die Schaltflächen entfernt und ein Ergebnis-Diagramm angehängt.

## Einrichten

### Im Dashboard

1. **Module → Umfragen** (nur im Hauptserver): **Maximale Dauer (Stunden)** festlegen.
2. **Inhalte & Automationen → Inhalte erstellen → Umfragen**: Kanal, **Frage**, **Antworten (2–10)** und Dauer eintragen, erstellen.
3. Laufende Umfragen erscheinen in der Liste mit Stimmenzahl und lassen sich dort mit **Beenden** abschließen.

Umfragen erstellen und beenden braucht im Dashboard wie beim Befehl das Discord-Recht „Nachrichten verwalten“.

### Per Befehl

Keine Einrichtung nötig – `/poll create` funktioniert sofort, sobald das Addon aktiv ist.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/poll create question option1 option2 [option3 … option10] [channel] [duration]` | „Nachrichten verwalten“ (und Schreibrecht im Zielkanal) | Postet die Umfrage im aktuellen oder angegebenen Kanal. Frage max. 256, Antworten max. 80 Zeichen. `duration` in Stunden (0–168); 0 oder leer = die eingestellte Maximaldauer, ohne Maximum unbegrenzt. |
| `/poll end message-id` | „Nachrichten verwalten“ | Beendet die Umfrage sofort (Nachrichten-ID der Umfrage-Nachricht) und zeigt das Ergebnis. |
| Schaltflächen unter der Umfrage | Alle | Stimme abgeben, ändern oder zurückziehen. |

## Einstellungen

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | **Umfragen aktiv**. |
| `maxDurationHours` | `24` | **Maximale Dauer (Stunden)**, 0–168. Längere Angaben werden gekürzt, 0 bei der Erstellung bedeutet „Maximum“. Steht hier `0`, gibt es kein Limit und Umfragen ohne Dauer laufen, bis sie beendet werden. |
| `allowMultiVote` | `false` | **Mehrfachauswahl erlauben**. Derzeit ohne Wirkung – jedes Mitglied hat genau eine Stimme. |

Gespeichert werden pro Umfrage Kanal, Nachricht, Frage, Antworten, Ende und Status, pro Stimme die gewählte Antwort.

## Beispiele

### Szenario: Termin abstimmen

```
/poll create question:Wann soll das Community-Event stattfinden?
             option1:Freitag 20 Uhr option2:Samstag 18 Uhr option3:Sonntag 15 Uhr
             duration:48
```

Bei `maxDurationHours: 24` läuft die Umfrage trotzdem nur 24 Stunden. Willst du 48 Stunden, erhöhe vorher die maximale Dauer.

### Szenario: Umfrage vorzeitig beenden

Rechtsklick auf die Umfrage-Nachricht → **Nachrichten-ID kopieren** (Entwicklermodus nötig) → `/poll end message-id:<ID>`. Im Dashboard reicht **Beenden** in der Liste.

## Häufige Probleme

**„Zu wenige Antworten“** – Mindestens zwei nicht leere Antworten angeben.

**Umfrage läuft kürzer als angegeben** – Die Dauer wird auf `maxDurationHours` begrenzt.

**Umfrage wurde während eines Neustarts fällig** – Kein Problem: Nach dem Start prüft Grumpy alle fälligen Umfragen und beendet sie nachträglich (Prüfung jede Minute).

**`/poll end` findet die Umfrage nicht** – Du hast die ID einer anderen Nachricht kopiert, oder die Umfrage ist schon beendet.

## Siehe auch

- [Vorschläge](GrumpySuggestions)
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
