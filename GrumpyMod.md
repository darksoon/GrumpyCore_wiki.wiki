# Moderation

Zuständig für automatischen Schutz, Anti-Nuke, manuelle Moderation und das Report-System.

---

## Automatischer Schutz

### Anti-Spam
Mehr als 5 Nachrichten in 5 Sekunden → automatische Verwarnung + Nachrichten löschen.

### Anti-Flood  
Dieselbe Nachricht 3x hintereinander → Verwarnung.

### Anti-Advertising
Discord-Invite-Links und externe URLs in nicht-erlaubten Channels werden gelöscht + Verwarnung.

---

## Anti-Nuke

Erkennt koordinierte oder versehentliche Server-Zerstörung in Echtzeit.

**Auslöser:**
- Massenhafte Channel-Löschungen (Schwellenwert konfigurierbar, Standard: 3 in 10 Sek)
- Massenhafte Bans (Standard: 5 in 10 Sek)
- Massenhafte Rollen-Löschungen (Standard: 3 in 10 Sek)

**Reaktion:**
1. Dem Verursacher werden sofort **alle Rollen entzogen**
2. Im konfigurierten `alert`-Channel erscheint eine Benachrichtigung mit Details (Aktion, Verursacher, Anzahl)
3. Die `alert-ping`-Rolle wird gepingt (falls konfiguriert)

**Konfiguration:**
```yaml
nuke-channel-threshold: 3   # Channel-Löschungen für Alert
nuke-ban-threshold: 5       # Bans für Alert
nuke-role-threshold: 3      # Rollen-Löschungen für Alert
nuke-time-window: 10        # Zeitfenster in Sekunden
```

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

Jede Verwarnung bekommt eine eindeutige **P#ID** (z.B. `P#42`). Diese IDs werden in der **Datenbank** (Prisma/PostgreSQL) gespeichert.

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

- **Screenshot:** Als Datei-Anhang direkt im Command anhängen — wird im Staff-Channel angezeigt
- Cooldown: 5 Min zwischen Reports
- Limit: 3 Reports pro Tag
- Mods/Admins können nicht gemeldet werden
- Staff sieht den Report im Staff-Channel mit Aktions-Buttons:  
  **❌ Ablehnen · ⚠️ Warn · ⏱️ Timeout · 👢 Kick · 🔨 Ban**
- Ein Klick auf einen Button führt die Aktion sofort aus und markiert den Report als bearbeitet

---

## Konfiguration (`configs/mod/config.yml`)

```yaml
spam-messages: 5           # Nachrichten-Limit
spam-interval: 5           # Zeitfenster (Sek)
flood-duplicates: 3        # Identische Nachrichten
allowed-link-channels: []  # Channel-IDs wo Links erlaubt sind
nuke-channel-threshold: 3  # Channel-Löschungen für Nuke-Alert
nuke-ban-threshold: 5      # Bans für Nuke-Alert
nuke-role-threshold: 3     # Rollen-Löschungen für Nuke-Alert
nuke-time-window: 10       # Zeitfenster (Sek)
warn-reset-hours: 24       # Stunden bis Warns resetten
timeout-duration: 600      # Timeout in Sek (Standard: 10 Min)
report-cooldown: 300       # Sek zwischen Reports
report-max-per-day: 3      # Max Reports pro User/Tag
```
