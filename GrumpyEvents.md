# Events (`events`)

> 🇬🇧 [English version](GrumpyEvents-EN)

Plane Events mit Zu- und Absagen per Schaltfläche. Zum Start pingt Grumpy alle, die zugesagt haben.

| | |
|---|---|
| Addon-Schalter | `addons.events` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Inhalte erstellen → Tab „Events“ (anlegen, bearbeiten, absagen) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Ein Event-Embed mit Titel, Beschreibung, Startzeit, Gastgeber und Teilnehmerliste.
- Drei Schaltflächen: ✅ **Zusage**, ❔ **Vielleicht**, ❌ **Absage**. Die Listen im Embed aktualisieren sich sofort.
- Optional eine Obergrenze für Zusagen – ist sie erreicht, sind weitere Zusagen gesperrt.
- Zur Startzeit werden die Schaltflächen deaktiviert und alle mit Zusage im Kanal angepingt (bei mehr als 100 Zusagen verteilt auf mehrere Nachrichten).

Die Startprüfung läuft jede Minute. Events können höchstens 366 Tage im Voraus geplant werden.

## Einrichten

### Im Dashboard

**Inhalte & Automationen → Inhalte erstellen → Events**:

- **Neues Event:** Kanal, **Titel**, **Beschreibung**, **Beginn** (Datum und Uhrzeit) und **Max. Teilnehmer (0 = unbegrenzt)** eintragen, erstellen.
- **Bearbeiten:** Titel, Beschreibung, Beginn und Teilnehmergrenze nachträglich ändern – das Embed wird angepasst.
- **Absagen:** Das Event wird gelöscht, die Nachricht entfernt.

Du brauchst im Dashboard Schreibrechte für den Bereich „Inhalte erstellen“.

### Per Befehl

Keine Einrichtung nötig – `/event create` im gewünschten Kanal ausführen.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/event create title in [description] [max-participants] [channel]` | „Server verwalten“ (und Schreibrecht im Zielkanal) | Legt das Event an. `in` = Zeit bis zum Start, z. B. `2h`, `3d`, `1d12h` (reine Zahl = Minuten). Titel max. 256, Beschreibung max. 1000 Zeichen. `max-participants` 1–1000, leer = unbegrenzt. |
| `/event list` | „Server verwalten“ (Standard-Freigabe) | Listet kommende Events mit Nummer, Kanal und Startzeit (nur für dich sichtbar). |
| `/event cancel id` | Gastgeber des Events oder „Server verwalten“ | Sagt das Event ab und löscht die Nachricht. `id` per Autovervollständigung. |
| Schaltflächen Zusage / Vielleicht / Absage | Alle | Eigene Antwort setzen oder ändern. |

„Server verwalten“ ist die Standard-Freigabe des Befehls; unter **Servereinstellungen → Integrationen** kannst du sie anpassen. `/event create` prüft das Recht zusätzlich selbst.

## Einstellungen

Das Modul hat keine YAML. Pro Event speichert Grumpy:

| Feld | Bedeutung |
|---|---|
| Nummer | Fortlaufende ID (`#3`) |
| Titel / Beschreibung | Inhalt des Embeds |
| Kanal / Nachricht | Wo das Event gepostet ist |
| Gastgeber | Wer das Event angelegt hat (darf es absagen) |
| Beginn | Startzeit |
| Max. Teilnehmer | 0 = unbegrenzt |
| Gestartet | Ob der Start-Ping schon erfolgt ist |
| Antworten | Pro Mitglied: Zusage, Vielleicht oder Absage |

## Beispiele

### Szenario: Spieleabend in drei Tagen

```
/event create title:Among-Us-Abend in:3d description:Treffpunkt im Sprachkanal „Lobby“ max-participants:10
```

Die ersten zehn Zusagen bekommen einen Platz, danach ist die Zusage-Schaltfläche für weitere Mitglieder gesperrt. Zum Start pingt Grumpy alle zehn.

### Szenario: Event verschieben

Im Dashboard unter **Inhalte erstellen → Events** beim Event auf **Bearbeiten** klicken und den **Beginn** ändern. Per Befehl geht das nicht – dort müsstest du absagen und neu anlegen (die Antworten gingen dabei verloren).

## Häufige Probleme

**„Ungültige Dauer“** – `in` ist eine Zeitspanne ab jetzt (`2h`, `1d12h`), kein Datum. Für ein festes Datum nimm das Dashboard.

**„Event ist voll“** – Die Teilnehmergrenze ist erreicht. Im Dashboard die Grenze erhöhen.

**Niemand wurde zum Start gepingt** – Es gab keine Zusagen, oder Grumpy kann im Kanal nicht mehr schreiben.

**Mitglied kann `/event cancel` nicht nutzen** – Nur der Gastgeber oder Mitglieder mit „Server verwalten“ dürfen absagen; zusätzlich muss der Befehl für das Mitglied in den Integrationen freigegeben sein.

## Siehe auch

- [Verlosungen](GrumpyGiveaways)
- [Ankündigungen](GrumpyAnnouncements)
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
