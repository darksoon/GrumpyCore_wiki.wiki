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

### 🔧 Module
- [Welcome](GrumpyWelcome) — Welcome-Banner, Verifizierung, Leave-Nachrichten
- [Moderation](GrumpyMod) — Mod-Tools, Auto-Mod, Anti-Nuke, Reports, **Server-Audit-Logger**
- [Tickets](GrumpyTickets) — Multi-Panel-System, Forms, Auto-Close, Reopen
- [News](GrumpyNews) — News per DM posten
- [Voice](GrumpyVoice) — Join-to-Create Voice-Channels mit Owner-Rechten
- [Music](GrumpyMusic) — Internet-Radio (TechnoBase.FM & Co.) im Voice-Channel mit Now-Playing-Status
- [Help](GrumpyHelp) — Auto-deployter Help-Hub mit Modul-Dropdown
- [Custom Commands](GrumpyCommands) — Admin-definierte Slash-Commands (`/cc add`, `/cmd`)

### 💬 Commands
- [Mod Commands](Mod-Commands) — `/mod warn` · `kick` · `ban` · `softban` · `note` · `mute` · `history` · …
- [Ticket Commands](Ticket-Commands) — `/tickets` & `/ticket` (close, claim, transfer, reopen, …)
- [Voice Commands](Voice-Commands) — `/voice rename` · `lock` · `limit` · `kick` · `trust` · `transfer` · `claim` · …
- [Preview Commands](Preview-Commands) — Welcome / Leave / Verify / CAPTCHA Vorschau

### 👥 Für Staff
- [Berechtigungen](Permissions) — Wer darf was
- [Mod-Workflow](Workflow) — Typischer Ablauf bei Regelverstößen

---

## ✨ Highlights der aktuellen Version

- **Music-Modul:** Internet-Radio im Voice-Channel — 7 vorkonfigurierte Stationen (TechnoBase.FM, HardBase.FM, …), Interactive- und Passive-Mode, Now-Playing-Status direkt unter dem Channel-Namen
- **Configurable Presence:** Rotierende Custom-Activities (`Watching X`, `Listening to Y`, `Playing /help`, …) statt Discord's Auto-„Im Sprachchat" — konfigurierbar in `config.yml`
- **Drei neue Module:** Voice (Join-to-Create), Help (Help-Hub) und CustomCmd (`/cmd`-Custom-Commands)
- **Voice:** Lobby-Channel triggert pro User einen eigenen Voice-Channel — `/voice rename`, `lock`, `limit`, `kick`, `trust`, `transfer`, `claim`. Auto-Cleanup wenn leer.
- **Help-Hub:** Auto-deployter Help-Channel mit Modul-Dropdown und Quick-Action-Buttons (Ticket öffnen, Verifizieren).
- **Custom Commands:** Admins erstellen per `/cc add` eigene Commands — Text, Embed oder Role-Toggle. Mehrschichtiger Sicherheits-Check gegen Privilege-Escalation via Role-Toggle.
- **Auto-Deployment**: Verify-, Ticket- und Help-Panels werden beim Start automatisch gepostet — und bei gelöschten Messages auf dem nächsten Start neu erstellt
- **Server-Audit-Logger**: Channel-, Rollen-, Member-, Profil-, Invite-, Webhook-, Emoji- und Message-Events landen automatisch im `mod-log`-Channel
- **Welcome-Banner als Default** für Join *und* Leave (900×300 Canvas, eigene Farben, Background-URL)
- **Leave** unterstützt drei Modi: `text` / `embed` / `banner`
- **Verify-Panel** mit voller Embed-Schema-Parität (Author, Thumbnail, Footer, Fields)
- **Console-Commands**: `stop` / `exit` / `quit` / `help` direkt in der Pelican-Konsole
- **Graceful Shutdown** bei SIGTERM (Pelican Stop) und SIGINT (Ctrl-C)
- **Per-Guild Slash-Commands** — sofort aktiv, kein 1h-Cache

---

## 📞 Support

Bei Fragen an **darksoon** wenden.
