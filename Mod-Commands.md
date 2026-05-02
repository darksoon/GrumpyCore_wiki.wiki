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

## /report @user [grund]

Meldet einen User an das Staff-Team.

- Optionaler Screenshot anhängen
- Cooldown: 5 Min zwischen Reports
- Limit: 3 Reports pro Tag
- Mods/Admins können nicht gemeldet werden

**Berechtigung:** Alle Member

---

## /botstatus

Zeigt Uptime, Memory, Ping und Status aller Addons.

**Berechtigung:** Administrator

---

## Dauer-Format

| Eingabe | Bedeutung |
|---|---|
| `10s` | 10 Sekunden |
| `5m` | 5 Minuten |
| `2h` | 2 Stunden |
| `7d` | 7 Tage |
