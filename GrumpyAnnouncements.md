# Ankündigungen (`announcements`)

> 🇬🇧 [English version](GrumpyAnnouncements-EN)

Plane Nachrichten, die Grumpy zu einem festen Zeitpunkt postet – einmalig oder wiederkehrend (täglich, wöchentlich, monatlich), optional mit Rollen-Ping.

| | |
|---|---|
| Addon-Schalter | `addons.announcements` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Inhalte erstellen → Reiter „Ankündigungen“ (Bereich „Inhalte erstellen“) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Regelmäßige Hinweise („Jeden Freitag Community-Abend“, „Backup heute Nacht“), ohne dass jemand daran denken muss.
- Einmalige Ankündigungen, die du jetzt vorbereitest und die später automatisch rausgehen.

Grumpy prüft jede Minute, ob eine Ankündigung fällig ist. Wiederkehrende Ankündigungen werden danach auf den nächsten Termin weitergeschoben. War der Bot länger offline, holt er **nicht** jede verpasste Wiederholung nach, sondern postet einmal und springt zum nächsten Termin in der Zukunft.

## Einrichten

### Im Dashboard

1. Öffne **Inhalte & Automationen → Inhalte erstellen** und wähle den Reiter **Ankündigungen**.
2. Wähle Kanal, Zeitpunkt, Text, Wiederholung und optional eine Ping-Rolle.
3. Speichern. Bestehende Ankündigungen kannst du dort auch **bearbeiten** (Kanal, Text, Zeitpunkt, Wiederholung, Ping-Rolle) oder abbrechen.

Das Dashboard prüft zusätzlich:
- Grumpy muss im Kanal lesen und schreiben dürfen, und **du** musst dort selbst schreiben dürfen.
- Eine Ping-Rolle, die nicht „erwähnbar“ ist (oder @everyone), darfst du nur setzen, wenn du selbst „@everyone, @here und alle Rollen erwähnen“ hast (oder Administrator/Inhaber bist). Das gilt auch, wenn du eine bestehende Ankündigung bearbeitest und die Ping-Rolle gar nicht änderst – dann wird die bereits eingetragene Rolle gegen deine Rechte geprüft.

### Per Befehl

```
/announce create channel:#news in:2h message:"Server-Wartung um 22 Uhr" recurring:Weekly ping-role:@Updates
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/announce create` | Server verwalten | Plant eine Ankündigung. Optionen: `channel` (Text- oder Ankündigungskanal, Pflicht), `in` (erste Sendung ab jetzt, z. B. `30m`, `2h`, `1d`, Pflicht), `message` (max. 1800 Zeichen, Pflicht), `recurring` (One-time only / Daily / Weekly / Monthly, Standard: einmalig), `ping-role` (optional). |
| `/announce list` | Server verwalten | Zeigt alle aktiven Ankündigungen mit ID, Kanal, nächstem Termin, Wiederholung und Textanfang (nur für dich sichtbar). |
| `/announce cancel` | Server verwalten | Bricht die Ankündigung mit der angegebenen `id` ab (Autovervollständigung schlägt aktive Ankündigungen vor). |

Zeitangaben: Zahl + Einheit `s`, `m`, `h`, `d`, kombinierbar (`1d12h`). Eine reine Zahl zählt als Minuten.

## Einstellungen

Keine YAML-Datei. Pro Ankündigung speichert Grumpy in der Datenbank:

| Feld | Bedeutung |
|---|---|
| Kanal | Zielkanal (Text- oder Ankündigungskanal) |
| Text | Nachrichtentext, max. 1800 Zeichen |
| Ping-Rolle | optional; wird in einer eigenen Zeile vor dem Text erwähnt |
| Nächster Termin | Zeitpunkt der nächsten Sendung, höchstens ca. 1 Jahr in der Zukunft |
| Wiederholung | keine, täglich, wöchentlich oder monatlich |
| Erstellt von | wer die Ankündigung angelegt hat |

Grenzen: höchstens **25 aktive Ankündigungen pro Server**.

## Beispiele

### Szenario: Wöchentlicher Community-Abend

1. `/announce create channel:#ankündigungen in:3d message:"Heute 20 Uhr Community-Abend im Voice!" recurring:Weekly ping-role:@Events`
2. Die erste Nachricht kommt in drei Tagen, danach jede Woche zur gleichen Uhrzeit.
3. Kein Bedarf mehr? `/announce list` → ID ablesen → `/announce cancel id:<ID>`.

### Szenario: Einmalige Wartungsmeldung

`/announce create channel:#status in:90m message:"Wartung startet jetzt, ca. 15 Minuten."` – ohne `recurring` wird sie genau einmal gesendet.

## Häufige Probleme

**„Ungültige Dauer“** – Das Format stimmt nicht (`2h30m` geht, `2 Stunden` nicht) oder der Zeitpunkt liegt mehr als ein Jahr in der Zukunft.

**Ankündigung wurde nicht gepostet** – Der Kanal wurde gelöscht oder Grumpy darf dort nicht schreiben. Der Fehler steht im Bot-Log (`[announcements]`). Wiederkehrende Ankündigungen laufen trotzdem weiter zum nächsten Termin.

**Limit erreicht** – Es gibt schon 25 aktive Ankündigungen. Brich alte mit `/announce cancel` ab.

**Befehl fehlt** – `addons.announcements` ist aus; nach dem Einschalten Bot neu starten.

## Siehe auch

- [Inhalte & Automationen im Dashboard](Dashboard-Content)
- [News](GrumpyNews) – formatierte News-Posts per DM
- [Events](GrumpyEvents)
