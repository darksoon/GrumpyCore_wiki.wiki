# Reminders — Persönliche Erinnerungen

GrumpyReminders lässt jeden User eigene Erinnerungen setzen (`/remind add`), die der Bot nach Ablauf per DM zustellt — mit Fallback in den Ursprungs-Kanal, falls DMs geschlossen sind.

---

## Aktivierung

In `configs/config.yml`:

```yaml
addons:
  reminders: true
```

> Das Modul ist **rein datenbankgestützt** — es gibt keine `configs/modules/reminders.yml`. Es gibt keine konfigurierbaren Einstellungen und somit auch keinen `reload`-Subcommand.

---

## Commands

### `/remind add <in> <message>`

Setzt eine neue Erinnerung.

| Option | Beschreibung |
|---|---|
| `in` | Dauer, z.B. `30m`, `2h`, `1d12h` (siehe Format unten) |
| `message` | Erinnerungstext, max. **500 Zeichen** |

```
/remind add in:30m message:Kaffee vom Herd nehmen
/remind add in:2h message:Meeting vorbereiten
/remind add in:1d12h message:Server-Backup prüfen
```

Antwort (ephemer):
```
⏰ Erinnerung R-42 gesetzt — ich melde mich in 1d 12h (in 1 Tag).
```

---

### `/remind list`

Zeigt bis zu 10 ausstehende Erinnerungen des Users, sortiert nach Fälligkeit.

```
/remind list
```

Format je Zeile: `R-<id>` · relativer Discord-Timestamp · Nachricht (auf 100 Zeichen gekürzt).

---

### `/remind cancel <id>`

Storniert eine eigene, noch nicht ausgelöste Erinnerung anhand der `R-#`-ID (nur die Zahl angeben).

```
/remind cancel id:42
```

Schlägt fehl, wenn die ID nicht existiert oder einem anderen User gehört.

---

## Dauer-Format

`parseDuration` akzeptiert Kombinationen aus `s` (Sekunden), `m` (Minuten), `h` (Stunden), `d` (Tagen) — oder eine reine Zahl (= Minuten).

| Eingabe | Bedeutung |
|---|---|
| `45` | 45 Minuten |
| `30m` | 30 Minuten |
| `2h` | 2 Stunden |
| `1d12h` | 1 Tag 12 Stunden |
| `1h30m` | 1 Stunde 30 Minuten |

- Maximal **1 Jahr** im Voraus (`60 * 24 * 365` Minuten) — alles darüber wird abgelehnt.
- Ungültige/unvollständige Eingaben (z.B. `1h garbage`) werden abgelehnt.

---

## Limits

| Limit | Wert |
|---|---|
| Max. gleichzeitig ausstehende Erinnerungen pro User | **25** |
| Max. Nachrichtenlänge | **500 Zeichen** |
| Max. Vorlaufzeit | **1 Jahr** |

Bei Erreichen des Limits muss zuerst eine bestehende Erinnerung mit `/remind cancel` storniert werden.

---

## Der Runner

Alle **30 Sekunden** scannt der Bot die Datenbank nach fälligen Erinnerungen (`remindAt <= now`) und feuert sie ab.

**Ablauf pro fälliger Erinnerung:**
1. Die Erinnerung wird **atomar geclaimt** (pro Zeile `deleteMany`, nicht nur gelesen) — dadurch liefert bei zwei sich überlappenden Ticks (z.B. wenn ein langsamer DM-Versand über den nächsten 30s-Tick hinausläuft) garantiert nur einer die Erinnerung aus.
2. Der Bot versucht, den User per **DM** zu erreichen (Embed mit Titel, Nachricht, Footer `R-<id>`).
3. **Fallback:** Schlägt die DM fehl (DMs geschlossen, kein gemeinsamer Server mehr), wird die Erinnerung stattdessen in den **Ursprungs-Kanal** gepostet, mit `@User`-Ping.
4. Ist auch der Kanal nicht erreichbar, wird nur eine Warnung geloggt — die Erinnerung gilt als verbraucht (aus der DB gelöscht) und wird nicht erneut versucht.

```
Tick alle 30s
  └─ fällige Erinnerungen atomar claimen
       └─ DM an User senden
            ├─ Erfolg → fertig
            └─ Fehlgeschlagen → Fallback: Ursprungs-Kanal + @Ping
                 └─ Kanal nicht erreichbar → nur Log-Warnung
```

---

## Berechtigungen

Alle Commands (`add`, `list`, `cancel`) sind für jeden Server-User nutzbar — es gibt keine Admin-Einschränkung. Nur der eigene User kann eigene Erinnerungen einsehen/stornieren. Nur auf Servern nutzbar (kein DM-Kontext für den Slash-Command selbst).
