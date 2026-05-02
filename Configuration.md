# Konfiguration

Die zentrale Config liegt in `configs/config.yml`. Alle wichtigen IDs werden hier eingetragen.

---

## config.yml — Komplette Übersicht

```yaml
# Bot-Zugangsdaten
token: "DEIN_BOT_TOKEN"
primary-guild: "DEINE_SERVER_ID"

# Optional: Discord Webhook für Crash-Meldungen
error-webhook: ""

# Addons — true = aktiv, false = deaktiviert
addons:
  GrumpyWelcome: true
  GrumpyMod: true
  GrumpyTickets: true
  GrumpyNews: true
  GrumpyMC: true

# Channel-IDs — alle hier eintragen
channels:
  welcome: "ID"       # Willkommens- & Leave-Nachrichten
  verify: "ID"        # Verifizierungs-Button
  mod-log: "ID"       # Mod-Log (automatisch)
  alert: "ID"         # Anti-Nuke Notfälle
  staff: "ID"         # Manuelle Mod-Aktionen
  support: "ID"       # Ticket-Panel
  ticket-log: "ID"    # Ticket-Transcripts
  news: "ID"          # News-Posts
  mc-status: "ID"     # Minecraft Status-Embed

# Rollen-IDs — alle hier eintragen
roles:
  unverified: "ID"    # Neue Member bis zur Verifizierung
  member: "ID"        # Nach erfolgreicher Verifizierung
  support:            # Wer Tickets verwalten darf (mehrere möglich)
    - "ID"            # z.B. Supporter
    - "ID"            # z.B. Moderator
  alert-ping: ""      # Rolle die bei Anti-Nuke gepingt wird (optional)

# Message-IDs — nach erstem Start aus der Konsole kopieren
message-ids:
  verify-panel: ""    # Verify-Button Nachricht
  ticket-panel: ""    # Ticket-Panel Nachricht
  mc-status: ""       # MC-Status Embed
```

---

## IDs kopieren

**Developer Mode aktivieren:**  
Discord → Einstellungen → Erweitert → **Entwicklermodus** ✓

| Was | Wie |
|---|---|
| Channel-ID | Rechtsklick auf Channel → ID kopieren |
| Rollen-ID | Server-Einstellungen → Rollen → Rechtsklick → ID kopieren |
| Server-ID | Rechtsklick auf Server-Icon → ID kopieren |
| User-ID | Rechtsklick auf User → ID kopieren |

---

## Message-IDs eintragen

Nach dem ersten Start erscheinen in der Konsole:
```
[GrumpyWelcome] Verify message posted: 1234567890 — save as message-ids.verify-panel
[GrumpyTickets] Ticket panel posted: 9876543210 — save as message-ids.ticket-panel
[GrumpyMC] Status message created: 1111222233 — save as message-ids.mc-status
```

Diese IDs in `configs/config.yml` eintragen → `reload`

---

## Addon-Configs

Jedes Addon hat zusätzlich eine eigene Config für spezifische Einstellungen:

| Datei | Inhalt |
|---|---|
| `configs/GrumpyWelcome/config.yml` | CAPTCHA-Timeout, Banner-Farben, Leave-Nachrichten |
| `configs/GrumpyMod/config.yml` | Spam-Schwellenwerte, Timeout-Dauer, Report-Cooldown |
| `configs/GrumpyTickets/config.yml` | Kategorien, Auto-Close Zeiten, Opening-Template |
| `configs/GrumpyNews/config.yml` | Admin-IDs, Reactions, Session-Timeout |
| `configs/GrumpyMC/config.yml` | MC-Host, Port, Update-Interval |

> Werden beim ersten Start **automatisch generiert**. Einfach Werte anpassen und `reload`.
