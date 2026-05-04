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

# Module — true = aktiv, false = deaktiviert
addons:
  welcome: true    # Willkommen, Verifizierung, Leave-Nachrichten
  mod: true        # Moderation, Anti-Spam, Anti-Nuke, Reports
  tickets: true    # Ticket-System mit Panels und Forms
  news: true       # News-Posts per DM

# Channel-IDs — alle hier eintragen
channels:
  welcome: "ID"       # Willkommens- & Leave-Nachrichten
  verify: "ID"        # Verifizierungs-Button
  mod-log: "ID"       # Mod-Log (automatisch)
  alert: "ID"         # Anti-Nuke Notfälle
  staff: "ID"         # Manuelle Mod-Aktionen & Reports
  support: "ID"       # Ticket-Panel(s)
  ticket-log: "ID"    # Ticket-Transcripts
  news: "ID"          # News-Posts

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
  ticket-panel: ""    # Ticket-Panel Nachricht (erstes Panel)
```

---

## Modul-Toggle

Die `addons:`-Sektion steuert welche Module aktiv sind. Die Schlüssel entsprechen den internen Modul-Namen:

| Schlüssel | Modul | Funktion |
|---|---|---|
| `welcome` | Welcome | Willkommen, Verifizierung, Raid-Schutz |
| `mod` | Moderation | Anti-Spam, Anti-Nuke, Reports, Warn-System |
| `tickets` | Tickets | Panels, Forms, Ticket-Verwaltung |
| `news` | News | News-Posts per Admin-DM |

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
[Welcome] Verify message posted: 1234567890 — save as message-ids.verify-panel
[Tickets] Ticket panel posted: 9876543210 — save as message-ids.ticket-panel
```

Diese IDs in `configs/config.yml` eintragen → Bot im Pelican Panel neu starten.

---

## Modul-Configs

Jedes Modul hat zusätzlich eine eigene Config für spezifische Einstellungen:

| Datei | Inhalt |
|---|---|
| `configs/welcome/config.yml` | CAPTCHA-Timeout, Banner-Farben, Leave-Nachrichten, Raid-Schutz |
| `configs/mod/config.yml` | Spam-Schwellenwerte, Timeout-Dauer, Anti-Nuke-Thresholds, Report-Cooldown |
| `configs/tickets/config.yml` | Panels, Kategorien, Forms, Auto-Close Zeiten |
| `configs/news/config.yml` | Admin-IDs, Reactions, Session-Timeout |

> Werden beim ersten Start **automatisch generiert**. Einfach Werte anpassen und Bot neu starten.
