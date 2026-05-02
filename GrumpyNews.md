# GrumpyNews

Admins können News per DM an den Bot schicken — er postet sie als formatierten Embed im News-Channel.

---

## Ablauf

1. Admin schreibt dem Bot **eine beliebige DM**
2. Bot fragt nach dem **Titel** (max. 256 Zeichen)
3. Admin antwortet mit Titel
4. Bot fragt nach dem **Inhalt** (max. 4000 Zeichen)
5. Admin antwortet mit Inhalt
6. Bot fragt nach optionalem **Bild-URL** (oder `skip`)
7. Bot zeigt **Vorschau** — "So posten? (ja / nein)"
8. `ja` → News wird gepostet + Reactions hinzugefügt

---

## Bilder

Nur direkte Bild-Links funktionieren (`.png`, `.jpg`, `.gif`, `.webp`).

**Empfohlen:** Bild in Discord hochladen → Rechtsklick → **Link kopieren**

---

## Konfiguration (`configs/GrumpyNews/config.yml`)

```yaml
admin-ids:
  - "DEINE_USER_ID"     # Wer News posten darf
  - "WEITERE_USER_ID"   # Mehrere erlaubt

reactions:
  - "👍"
  - "❤️"
  - "🎉"

session-timeout: 600    # Sekunden bis Session abläuft (Standard: 10 Min)
```

**User-ID:** Developer Mode an → Rechtsklick auf User → ID kopieren
