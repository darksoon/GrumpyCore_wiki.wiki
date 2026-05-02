# GrumpyMod

Zuständig für automatischen Schutz, manuelle Moderation und das Report-System.

---

## Automatischer Schutz

### Anti-Spam
Mehr als 5 Nachrichten in 5 Sekunden → automatische Verwarnung + Nachrichten löschen.

### Anti-Flood  
Dieselbe Nachricht 3x hintereinander → Verwarnung.

### Anti-Advertising
Discord-Invite-Links und externe URLs in nicht-erlaubten Channels werden gelöscht + Verwarnung.

### Anti-Nuke
Massenhafte Channel-Löschungen oder Bans → Alert-Channel Nachricht + Rollen-Entzug beim Verursacher.

---

## Warn-Eskalation

| Stufe | Aktion |
|---|---|
| 1 | DM-Warnung |
| 2 | DM-Warnung #2 |
| 3 | Timeout (Standard: 10 Min) |
| 4 | Kick |
| 5+ | Ban |

Verwarnungen resetten nach **24 Stunden** (konfigurierbar).

---

## Punishment-IDs

Jede Verwarnung bekommt eine eindeutige **P#ID** (z.B. `P#42`).

- History anzeigen: `/history @user`
- Einzelne löschen: `/mod unwarn 42`
- Alle Commands: [[Mod-Commands]]

---

## Mod-Log

Alle Events werden automatisch im konfigurierten Channel geloggt mit User-Avatar.

| Event | Farbe |
|---|---|
| 👋 Join | Grün |
| 🚪 Leave | Grau |
| 👢 Kick | Orange |
| 🔨 Ban | Rot |
| ✅ Unban | Grün |
| ⚠️ Warn | Gelb |
| ⏱️ Timeout | Lila |
| ✏️ Nick-Änderung | Blau |
| 🟣 Rolle vergeben/entfernt | Lila/Dunkel |
| 📢 Channel erstellt/gelöscht | Türkis/Rot |
| ⚙️ Server-Settings | Orange |

---

## Report-System

```
/report @User [Grund] [Screenshot optional]
```

- Cooldown: 5 Min zwischen Reports
- Limit: 3 Reports pro Tag
- Staff sieht Report im Staff-Channel mit Aktions-Buttons:
  **❌ Ablehnen · ⚠️ Warn · ⏱️ Timeout · 👢 Kick · 🔨 Ban**

---

## Konfiguration (`configs/GrumpyMod/config.yml`)

```yaml
spam-messages: 5           # Nachrichten-Limit
spam-interval: 5           # Zeitfenster (Sek)
flood-duplicates: 3        # Identische Nachrichten
allowed-link-channels: []  # Channel-IDs wo Links erlaubt sind
nuke-channel-threshold: 3  # Channel-Löschungen für Nuke-Alert
nuke-ban-threshold: 5      # Bans für Nuke-Alert
nuke-time-window: 10       # Zeitfenster (Sek)
warn-reset-hours: 24       # Stunden bis Warns resetten
timeout-duration: 600      # Timeout in Sek (Standard: 10 Min)
report-cooldown: 300       # Sek zwischen Reports
report-max-per-day: 3      # Max Reports pro User/Tag
```
