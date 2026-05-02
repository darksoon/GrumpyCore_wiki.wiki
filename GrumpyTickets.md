# GrumpyTickets

Privates Thread-basiertes Ticket-System mit Kategorien, Prioritäten und Auto-Close.

---

## Ablauf

1. User klickt **🎫 Ticket erstellen** im Support-Channel
2. Kategorie wählen (Support / Bug-Report / Bewerbung / Sonstiges)
3. Privater Thread öffnet sich
4. Support-Team wird gepingt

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

## Auto-Close

1. **48h** Inaktivität → Warnung im Ticket + DM
2. **+24h** keine Reaktion → automatisch geschlossen

Konfigurierbar in `configs/GrumpyTickets/config.yml`:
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
- User bekommt DM und kann mit **1-5 ⭐** bewerten

---

## Kategorien anpassen

`configs/GrumpyTickets/config.yml`:
```yaml
categories:
  - name: "Support"
    emoji: "🔧"
  - name: "Bug-Report"
    emoji: "🐛"
  - name: "Bewerbung"
    emoji: "📋"
  - name: "Sonstiges"
    emoji: "❓"
```

→ [[Ticket-Commands]]
