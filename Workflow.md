# Mod-Workflow

Typische Abläufe im Moderations-Alltag.

---

## Regelverstoß — manuell

```
1. /mod warn @User [Regelverstoß]
   → User bekommt DM
   → Eintrag im Staff-Channel mit P#ID
   → Mod-Log aktualisiert

2. Wiederholt? → /mod warn erneut → automatische Eskalation:
   Stufe 3 → Timeout (10 Min)
   Stufe 4 → Kick  
   Stufe 5+ → Ban
```

---

## Report bearbeiten

```
1. User meldet jemanden: /report @User [Grund] [Screenshot als Dateianhang optional]
2. Report erscheint im Staff-Channel
3. Mod prüft den Fall
4. Aktion klicken:
   ❌ Ablehnen  → als abgelehnt markiert
   ⚠️ Warn      → Verwarnung erteilt
   ⏱️ Timeout   → 10 Min Timeout
   👢 Kick      → sofort
   🔨 Ban       → sofort
```

---

## Ticket bearbeiten

```
1. Neues Ticket → Support-Rollen werden gepingt
2. 📌 Claim klicken → Ticket wird zugewiesen
3. Problem lösen
4. 🔒 Schließen → Transcript + Rating-DM an User

Falls weg müssen:
→ 📌 Unclaim → anderer Supporter kann claimen
```

---

## Inaktives Ticket

```
Bot macht das automatisch:
- 48h keine Aktivität → Warnung im Ticket + DM
- +24h keine Reaktion → automatisch geschlossen
```

---

## Verwarnung korrigieren

```
Falsche Verwarnung?
→ /mod warns @User → P#ID notieren
→ /mod unwarn [ID] → nur diese löschen
  (Berechtigung: Server verwalten)

Alle löschen:
→ /mod clearwarns @User
  (Berechtigung: Administrator)
```

---

## Ban aufheben

```
/mod unban [User-ID]
→ User-ID aus Mod-Log oder Audit-Log kopieren
```

---

## Tipps

- **Immer einen Grund angeben** — erscheint im Mod-Log + in der DM an den User
- **P#IDs notieren** wenn Fälle dokumentiert werden müssen
- **Rollen-Hierarchie** beachten — Bot blockiert automatisch bei höherrangigen Usern
