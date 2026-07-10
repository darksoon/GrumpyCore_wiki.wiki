# YouTube — Upload-Benachrichtigungen

GrumpyYoutube beobachtet YouTube-Kanäle und postet automatisch eine Ankündigung, sobald ein neues Video hochgeladen wird. Kein API-Key nötig — der Bot liest den öffentlichen Atom-Feed jedes Kanals.

---

## Aktivierung

In `configs/config.yml`:

```yaml
addons:
  youtube: true   # Standard: true (aktiv sobald der Bot startet)
```

Keine weiteren Pflichtfelder in `config.yml` — Ziel-Channel, Ping-Rolle und die beobachteten Kanäle werden komplett per Slash-Command in der Datenbank verwaltet.

> **Kein API-Key erforderlich!** Anders als die meisten YouTube-Integrationen nutzt GrumpyYoutube keine YouTube-Data-API. Stattdessen wird pro beobachtetem Kanal `https://www.youtube.com/feeds/videos.xml?channel_id=...` abgerufen — ein öffentlicher Atom-Feed, den YouTube für jeden Kanal kostenlos und ohne Anmeldung bereitstellt. Das Modul funktioniert damit **sofort** nach Aktivierung, ohne Google-Cloud-Projekt, Quota oder Zugangsdaten.

---

## Konfigurationsdatei

Es gibt **keine** `configs/modules/youtube.yml`. Das Modul hat keine eigenen einstellbaren Werte (Poll-Intervall, Limits etc. sind fest im Code verdrahtet) — die gesamte Konfiguration passiert über `/youtube add`.

---

## Commands

Alle Unterbefehle benötigen die Berechtigung **Manage Guild** und sind nur auf Servern nutzbar (kein DM).

### `/youtube add`

Beobachtet einen neuen YouTube-Kanal.

| Option | Pflicht | Beschreibung |
|---|---|---|
| `channel-id` | ✅ | YouTube-Kanal-ID (beginnt mit `UC`, 24 Zeichen gesamt) |
| `channel` | ❌ | Text-/Ankündigungskanal für die Ankündigungen (Standard: aktueller Kanal) |
| `ping-role` | ❌ | Rolle, die bei neuen Videos gepingt wird |
| `label` | ❌ | Anzeigename für den Kanal, z. B. `"MainChannel"` |

```
/youtube add channel-id:UCxxxxxxxxxxxxxxxxxxxxxx
/youtube add channel-id:UCxxxxxxxxxxxxxxxxxxxxxx channel:#videos ping-role:@YouTube-Fans label:MainChannel
```

> Die Kanal-ID ist **nicht** der `@handle`-Name aus der URL — sie muss mit `UC` beginnen. Man findet sie z. B. im Seitenquelltext des Kanals oder über diverse Online-Tools.

**Limit:** maximal **10** beobachtete Kanäle pro Server.

---

### `/youtube remove <id>`

Entfernt eine Beobachtung anhand der ID aus `/youtube list`.

```
/youtube remove id:3
```

---

### `/youtube list`

Listet alle beobachteten Kanäle des Servers mit ID, Ziel-Channel, Label/Kanal-ID und ggf. Ping-Rolle.

```
/youtube list
```

---

## Ablauf & Besonderheiten

- **Poll-Intervall:** alle **10 Minuten** wird jeder aktive Watch geprüft.
- **Kein Backlog beim ersten Abo:** Wird ein Kanal neu hinzugefügt, postet der Bot **nicht** die komplette Upload-Historie. Beim allerersten Poll-Durchlauf wird nur das aktuell neueste Video als Baseline (`lastVideoId`) gespeichert — erst ab dem nächsten wirklich neuen Video gibt es eine Ankündigung.
- **Mehrere neue Videos pro Tick:** Sind seit dem letzten Check mehrere Videos hochgeladen worden, postet der Bot maximal **3** davon pro Durchlauf (älteste zuerst), um ein Zufluten des Kanals zu verhindern.
- **Fehler-Backoff:** Schlägt der Feed-Abruf oder das Parsen fehl, wird ein Fehlerzähler (`consecutiveFailures`) hochgezählt. Nach **10 aufeinanderfolgenden Fehlversuchen** wird der Watch pausiert und erst nach **24 Stunden** automatisch wieder aktiv. Ein einzelner erfolgreicher Abruf (auch ohne neues Video) setzt den Zähler zurück auf 0.
- **Ankündigung:** rotes Embed mit Videotitel, Link und Zeitstempel; optional Ping der hinterlegten Rolle.

---

## Berechtigungen

| Aktion | Berechtigung |
|---|---|
| `/youtube add` / `remove` / `list` | Manage Guild |
| Bot zum Posten der Ankündigung | `Send Messages` im Ziel-Channel |
