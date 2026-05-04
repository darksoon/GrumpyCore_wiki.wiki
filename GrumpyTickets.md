# Tickets

Privates Thread-basiertes Ticket-System mit mehreren Panels, Formularen, Kategorien, Prioritäten und Auto-Close.

---

## Ablauf

1. User klickt **🎫 Ticket erstellen** im Support-Channel (oder einem anderen konfigurierten Panel-Channel)
2. Kategorie wählen (z.B. Support / Bug-Report / Bewerbung / Sonstiges)
3. Falls für die Kategorie ein Formular konfiguriert ist: **Discord Modal** öffnet sich mit Eingabefeldern
4. Privater Thread öffnet sich mit den Antworten aus dem Formular
5. Support-Team wird gepingt

---

## Mehrere Panels

Es können **mehrere Ticket-Panels** in verschiedenen Channels eingerichtet werden, jeweils mit eigenen Kategorien und Discord-Kategorie-Gruppen (wo die Threads erstellt werden).

**Konfiguration in `configs/tickets/config.yml`:**
```yaml
panels:
  - channel: "CHANNEL_ID_1"
    label: "Support-Tickets"
    categories:
      - name: "Support"
        emoji: "🔧"
        discord-category: "CATEGORY_ID"
      - name: "Bug-Report"
        emoji: "🐛"
        discord-category: "CATEGORY_ID"
  - channel: "CHANNEL_ID_2"
    label: "Bewerbungen"
    categories:
      - name: "Bewerbung"
        emoji: "📋"
        discord-category: "CATEGORY_ID"
```

---

## Ticket Forms (Modals)

Pro Kategorie kann ein **Discord Modal** (Formular) konfiguriert werden, das sich beim Klick auf die Kategorie öffnet. Der User beantwortet die Fragen — die Antworten erscheinen als erster Post im Ticket-Thread.

```yaml
categories:
  - name: "Bewerbung"
    emoji: "📋"
    discord-category: "CATEGORY_ID"
    form:
      - label: "Wie heißt du?"
        placeholder: "Dein Minecraft-Name"
        required: true
      - label: "Wie alt bist du?"
        placeholder: "z.B. 18"
        required: true
      - label: "Warum möchtest du Supporter werden?"
        style: paragraph
        required: true
```

---

## Max Tickets pro User

Jeder User kann gleichzeitig nur eine begrenzte Anzahl offener Tickets haben (Standard: 1). Versucht ein User ein weiteres Ticket zu öffnen, bekommt er eine Fehlermeldung.

```yaml
max-open-tickets: 1   # Maximale offene Tickets pro User
```

---

## Prioritäten

| Button | Farbe | Bedeutung |
|---|---|---|
| 🟢 Niedrig | Grün | Kann warten |
| 🟡 Mittel | Gelb | Normal (Standard) |
| 🔴 Hoch | Rot | Dringend |

Thread-Name und Embed-Farbe ändern sich mit der Priorität. Nur Support-Mitarbeiter können umschalten.

---

## Buttons

| Button | Wer | Funktion |
|---|---|---|
| 📌 Claim | Support | Ticket übernehmen |
| 📌 Unclaim | Support | Freigeben |
| 🔒 Schließen | Support + Ersteller | Schließen + Transcript + Rating |
| 🟢/🟡/🔴 | Support | Priorität setzen |

---

## Transfer

```
/ticket transfer @User
```

Übergibt das aktuelle Ticket an einen anderen Support-Mitarbeiter. Der alte Claimer wird entfernt, der neue übernimmt.

**Berechtigung:** Support-Rollen

---

## Auto-Close

1. **48h** Inaktivität → Warnung im Ticket + DM
2. **+24h** keine Reaktion → automatisch geschlossen

Konfigurierbar in `configs/tickets/config.yml`:
```yaml
auto-close-enabled: true
auto-close-warn-hours: 48
auto-close-close-hours: 24
```

---

## Out-of-Service

Tickets außerhalb der Support-Zeiten bekommen eine Warnung:
```yaml
out-of-service-enabled: true
service-start-hour: 8    # 08:00 Uhr
service-end-hour: 22     # 22:00 Uhr
out-of-service-message: "⚠️ Außerhalb der Support-Zeiten..."
```

---

## Transcript & Bewertung

Beim Schließen:
- HTML-Transcript wird in `ticket-log` Channel hochgeladen
- User bekommt DM mit einer **Zusammenfassung** des Tickets (Bearbeiter, Dauer, Kategorie)
- User kann mit **1-5 ⭐** bewerten

---

→ [[Ticket-Commands]]
