# Mod Commands

Alle manuellen Moderations-Commands. Nur für User mit den entsprechenden Berechtigungen sichtbar.

---

## /mod

| Command | Berechtigung | Funktion |
|---|---|---|
| `/mod warn @user [grund]` | Mitglieder moderieren | Verwarnen (P#ID) |
| `/mod timeout @user [dauer] [grund]` | Mitglieder moderieren | Timeout (10m, 1h, 7d) |
| `/mod untimeout @user` | Mitglieder moderieren | Timeout aufheben |
| `/mod kick @user [grund]` | Mitglieder kicken | Kicken |
| `/mod ban @user [grund] [dauer]` | Mitglieder bannen | Bannen |
| `/mod unban [user-id]` | Mitglieder bannen | Entbannen |
| `/mod warns @user` | Mitglieder moderieren | Verwarnungen anzeigen |
| `/mod unwarn [id]` | Server verwalten | Einzelne Verwarnung (P#ID) löschen |
| `/mod clearwarns @user` | Administrator | Alle Verwarnungen löschen |

> **Wichtig:** Du kannst nur User moderieren die einen niedrigeren Rang haben als du.

---

## /history @user

Zeigt die komplette Punishment-History mit klickbaren Tabs:

- ⚠️ **Warns** — alle Verwarnungen mit P#ID, Datum, Moderator
- 👢 **Kicks**
- 🔨 **Bans**
- ⏱️ **Timeouts**

**Berechtigung:** Mitglieder moderieren

---

## /report @user [grund] [screenshot]

Meldet einen User an das Staff-Team.

| Parameter | Beschreibung |
|---|---|
| `@user` | Der zu meldende User |
| `[grund]` | Pflichtfeld — kurze Beschreibung des Vorfalls |
| `[screenshot]` | Optional — Datei-Anhang (Bild) als Beweis |

- Der Screenshot wird direkt im Staff-Channel angezeigt
- Cooldown: 5 Min zwischen Reports
- Limit: 3 Reports pro Tag
- Mods/Admins können nicht gemeldet werden
- Im Staff-Channel erscheinen **Aktions-Buttons** direkt am Report:  
  **❌ Ablehnen · ⚠️ Warn · ⏱️ Timeout · 👢 Kick · 🔨 Ban**
- Ein Klick auf einen Button führt die Aktion sofort aus

**Berechtigung:** Alle Member

---

## /botstatus

Zeigt Uptime, Memory, Ping und Status aller Module.

**Berechtigung:** Administrator

---

## Dauer-Format

| Eingabe | Bedeutung |
|---|---|
| `10s` | 10 Sekunden |
| `5m` | 5 Minuten |
| `2h` | 2 Stunden |
| `7d` | 7 Tage |
