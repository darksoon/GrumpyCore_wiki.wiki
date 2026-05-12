# GrumpyCore — Wiki

Willkommen im offiziellen Wiki für **GrumpyCore**, den Discord-Bot von Minetechworld.de.

> Entwickelt von **darksoon** · [GitHub](https://github.com/darksoon/GrumpyCore)

---

## 🚀 Schnellstart

1. Dateien auf den Pelican-Server hochladen
2. `configs/config.yml` ausfüllen → [Konfiguration](Configuration)
3. Bot starten — Verify- und Ticket-Panels werden **automatisch gepostet**
4. Fertig!

> Keine `.env` mehr nötig, keine Message-IDs mehr von Hand kopieren —
> alles läuft über `configs/config.yml` und die Datenbank.

---

## 🛠️ Tech Stack

| Was | Womit |
|---|---|
| Framework | [Sapphire.js](https://sapphirejs.dev) 5.5 |
| Datenbank | Prisma 7 — SQLite (Default) / MySQL / MariaDB / PostgreSQL |
| Validierung | Zod 4 |
| Discord | discord.js 14 |
| Node.js | 20+ |
| Sprachen | Deutsch 🇩🇪 / Englisch 🇬🇧 |

---

## 📚 Inhaltsverzeichnis

### ⚙️ Setup
- [Installation](Installation) — Pelican Panel, Bot starten, Console-Commands
- [Konfiguration](Configuration) — config.yml, alle IDs eintragen

### 🔧 Core-Module
- [Welcome](GrumpyWelcome) — Welcome-Banner, Verifizierung, Leave-Nachrichten
- [Moderation](GrumpyMod) — Mod-Tools, Auto-Mod, Anti-Nuke, Reports, **Server-Audit-Logger**
- [Tickets](GrumpyTickets) — Multi-Panel-System, Forms, Auto-Close, Reopen
- [News](GrumpyNews) — News per DM posten
- [Voice](GrumpyVoice) — Join-to-Create Voice-Channels mit Owner-Rechten
- [Music / Radio](GrumpyMusic) — Internet-Radio (TechnoBase.FM & Co.) im Voice-Channel
- [Help](GrumpyHelp) — Auto-deployter Help-Hub mit Modul-Dropdown
- [Custom Commands](GrumpyCommands) — Admin-definierte Slash-Commands (`/cc add`, `/cmd`)

### 🆕 Neue Module
- [Reaction Roles](GrumpyReactionRoles) — Self-Service Rollen per Button & Dropdown
- [Leveling](GrumpyLeveling) — XP, Rang-Karten, Leaderboard, Rollen-Belohnungen
- [Suggestions](GrumpySuggestions) — Vorschlagsystem mit 👍/👎-Voting & Status-Management
- [Polls](GrumpyPolls) — Live-Abstimmungen mit bis zu 10 Optionen & Balkendiagramm
- [Starboard](GrumpyStarboard) — ⭐ Beste Nachrichten automatisch hervorheben

### 💬 Commands-Referenz
- [Mod Commands](Mod-Commands) — `/mod warn` · `kick` · `ban` · `softban` · `note` · `mute` · `history` · …
- [Ticket Commands](Ticket-Commands) — `/tickets` & `/ticket` (close, claim, transfer, reopen, …)
- [Voice Commands](Voice-Commands) — `/voice rename` · `lock` · `limit` · `kick` · `trust` · `transfer` · `claim` · …
- [Preview Commands](Preview-Commands) — Welcome / Leave / Verify / CAPTCHA Vorschau

### 👥 Für Staff
- [Berechtigungen](Permissions) — Wer darf was
- [Mod-Workflow](Workflow) — Typischer Ablauf bei Regelverstößen

---

## ✨ Highlights der aktuellen Version

### Neue Module (2026)
- **Reaction Roles:** Self-Service Rollen-Panels — Buttons oder Dropdowns, MaxSelections, ExclusiveRoles, RequiredRole. Setup per `/reactionrole panel|group|role`.
- **Leveling:** MEE6-kompatibles XP-System — Message-XP (mit Cooldown), Voice-XP (60s-Interval), Canvas-Rang-Karten, Canvas-Level-Up-Karten, Leaderboard mit Pagination, Rollen-Belohnungen.
- **Suggestions:** Vorschlagsystem mit 👍/👎, 5 Status-States, Admin-DM-Notify, Cooldown, Staff-Rollen-Config.
- **Polls:** Live-Voting mit Buttons, Vote wechseln/zurückziehen, Balkendiagramm bei Beendigung.
- **Starboard:** Automatische Hervorhebung beliebter Nachrichten, Self-Star-Schutz, Live-Zähler.

### Core-Features
- **Music-Modul:** Internet-Radio im Voice-Channel — 7 vorkonfigurierte Stationen, Interactive- und Passive-Mode, Now-Playing-Status direkt unter dem Channel-Namen
- **Configurable Presence:** Rotierende Custom-Activities statt Discord's Auto-„Im Sprachchat"
- **File-Logging:** Minecraft-Style Log-Rotation (`logs/latest.log` → `.log.gz`), konfigurierbare Retention
- **Config Auto-Heal:** Beim Start ergänzt der Bot fehlende Addon-Toggles und Channel-Felder in `config.yml`
- **Auto-Deployment:** Verify-, Ticket- und Help-Panels werden automatisch (re-)gepostet
- **Server-Audit-Logger:** Channel-, Rollen-, Member-, Profil- und Message-Events im mod-log
- **Console-Commands:** `stop` / `exit` / `quit` / `help` in der Pelican-Konsole

---

## 📞 Support

Bei Fragen an **darksoon** wenden.
