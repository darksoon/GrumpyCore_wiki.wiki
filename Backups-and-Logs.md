# Backups & Logs

> 🇬🇧 [English version](Backups-and-Logs-EN)

## Backups

### Was du sichern solltest

| Was | Wo | Warum |
|---|---|---|
| **Datenbank** | SQLite-Datei aus `DATABASE_URL` (Standard `grumpy.db`, beim Pelican-Egg `database.sqlite`) | Verwarnungen, Tickets, XP, Feeds, Trigger, Eigene Befehle, Panels, Dashboard-Sitzungen und -Protokoll – alles, was nicht in YAML steht |
| **Konfiguration** | `configs/` (inkl. `config.yml`, `modules/*.yml`, evtl. `*.broken.yml`) | Alle Einstellungen |
| **`.env`** | Arbeitsverzeichnis | Nur falls du Geheimnisse dort ablegst |
| Logs (optional) | `logs/` | Für spätere Fehleranalyse |

Den Code selbst musst du nicht sichern – der kommt aus dem Repository.

### So sicherst du richtig

- **Vor jedem Update** eine Kopie der Datenbank ziehen (siehe [Update & Deploy](Update-and-Deploy)).
- Die SQLite-Datei am besten bei **gestopptem Bot** kopieren. Im laufenden Betrieb gehören eventuelle `-wal`/`-shm`-Dateien mit dazu, sonst kann die Kopie unvollständig sein.
- Backups enthalten Token und Secrets (`config.yml`, `.env`, `minecraft.yml`): Dateirechte eng setzen (z. B. `600`) und nicht öffentlich ablegen.
- Wiederherstellen: Bot stoppen, Datei(en) zurückkopieren, `npm run db:push` (bringt das Schema auf den Stand des Codes), Bot starten.

### Server-Backup im Dashboard

Unabhängig davon kann das Dashboard die **Discord-Struktur** eines Servers sichern: Rollen, Kategorien, Kanäle und Kanalrechte als JSON – beim Hauptserver zusätzlich Modul-Schalter und Kanal-/Rollenzuordnungen. Der Import zeigt vorher eine Vorschau und löscht nichts. Details: [Server-Backup](Dashboard-Backup).

Das ersetzt **nicht** die Sicherung der Datenbank.

## Logs

### Konsole

Alles, was Grumpy ausgibt, siehst du in der Pelican-Konsole, mit `journalctl -u <dienst>` oder `docker logs`. Mit `NODE_ENV=development` wird es ausführlicher.

### Datei-Logs

Mit `logging.enabled: true` (Standard) spiegelt Grumpy die Konsole in Dateien – im Stil eines Minecraft-Servers:

```
logs/
├── latest.log             aktueller Lauf
├── 2026-09-26-1.log.gz    vorheriger Lauf von heute
├── 2026-09-26-2.log.gz    zweiter Neustart am selben Tag
└── 2026-09-25-1.log.gz
```

- Beim Start wird das alte `latest.log` gepackt und nach Datum + laufender Nummer benannt.
- Wächst `latest.log` im Betrieb über `logging.maxSizeMb` (Standard 50 MB), wird es sofort rotiert.
- Archive älter als `logging.retentionDays` (Standard 7) werden beim Start und danach alle 6 Stunden gelöscht; `0` behält alles.
- Kommt die Platte nicht hinterher, lässt Grumpy Zeilen nur in der **Datei** aus und vermerkt, wie viele es waren. Die Konsole bleibt vollständig.

Alle Schlüssel: [Konfiguration](Configuration).

### Fehler-Webhook

Trag unter `errorWebhook` in `config.yml` die URL eines Discord-Webhooks ein. Dann meldet Grumpy dorthin:

- Abstürze und unbehandelte Fehler,
- Verbindungsprobleme mit Discord, nach denen er sich beendet,
- ungültige Werte in Modul-YAMLs (welche Felder auf Standard zurückgefallen sind).

Gleiche Meldungen werden 60 Sekunden lang zusammengefasst, damit ein wiederkehrender Fehler den Kanal nicht flutet. Ist der Webhook kaputt oder gedrosselt, ignoriert Grumpy das still.

### Protokoll in Discord

- **Mod-Log** (`channels.mod-log`): Moderationsaktionen, Server-Audit (Kanäle, Rollen, Mitglieder, Nachrichten …) und jede Änderung über das Dashboard.
- **Ticket-Log** (`channels.ticket-log`): Ticket-Verlauf und Transkripte.
- **Dashboard-Protokoll:** siehe [Audit-Log](Dashboard-Audit-Log).

## Siehe auch

- [Update & Deploy](Update-and-Deploy)
- [Fehlersuche](Troubleshooting)
