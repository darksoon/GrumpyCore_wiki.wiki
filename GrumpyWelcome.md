# GrumpyWelcome

Zuständig für Willkommensnachrichten, Verifizierung und Leave-Nachrichten.

---

## Welcome-Banner

Wenn ein neuer Member joint, postet der Bot ein **dynamisches Bild** im Welcome-Channel:

- Runder Avatar mit farbigem Ring
- Username (Schriftgröße passt sich automatisch an)
- Mitgliedsnummer (#247)
- Progress-Bar
- Server-Name

**Anpassen** in `configs/GrumpyWelcome/config.yml`:
```yaml
banner-enabled: true
banner-background-color: "#1a1a2e"   # Hintergrundfarbe
banner-accent-color: "#ff6b35"       # Avatar-Ring, Bar, Labels
banner-text-color: "#ffffff"         # Username-Farbe
banner-background-url: ""            # Eigenes Hintergrundbild (https://...)
```

> Für Hintergrundbilder: Bild in Discord hochladen → Rechtsklick → Link kopieren

---

## Verifizierung

**Ablauf:**
1. Neuer Member joined → bekommt `Unverified`-Rolle (sieht nur #verify)
2. Bot pingt ihn kurz in #verify (löscht sich nach 10 Sek)
3. User klickt **📋 Regeln akzeptieren & Verifizieren**
4. Bot schickt CAPTCHA per DM (Matheaufgabe)
5. Richtig → `Unverified` weg, `Member`-Rolle drauf

**Bei gesperrten DMs:** Bot zeigt Anleitung wie man DMs aktiviert.

**3 Fehlversuche** → User wird automatisch gekickt.

**Einstellungen:**
```yaml
captcha-timeout: 300        # Sekunden bis CAPTCHA abläuft
max-captcha-attempts: 3     # Fehlversuche vor Kick
```

---

## Leave-Nachrichten

Zufällige Nachricht wenn ein Member den Server verlässt.

**Anpassen:**
```yaml
leave-messages:
  - "😤 **{user}** ist davongeflogen!"
  - "💨 **{user}** hat das Weite gesucht."
  - "🚪 **{user}** hat die Tür hinter sich zugeknallt."
  - "👋 **{user}** hat uns den Rücken gekehrt."
  - "Eigene Nachricht hier..."
```
`{user}` wird durch den Username ersetzt.

---

## /preview Commands

| Command | Funktion |
|---|---|
| `/preview welcome` | Banner mit eigenem Avatar |
| `/preview welcome @user` | Banner mit anderem User |
| `/preview leave` | Alle Leave-Nachrichten anzeigen |
| `/preview verify` | Verify-Button Vorschau |

**Berechtigung:** Server verwalten
