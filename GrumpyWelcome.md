# Welcome

Zuständig für Willkommensnachrichten, Verifizierung, Raid-Schutz und Leave-Nachrichten.

---

## Welcome-Banner

Wenn ein neuer Member joint, postet der Bot ein **dynamisches Bild** im Welcome-Channel:

- Runder Avatar mit farbigem Ring
- Username (Schriftgröße passt sich automatisch an)
- Mitgliedsnummer (#247)
- Progress-Bar
- Server-Name

**Anpassen** in `configs/welcome/config.yml`:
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
4. Bot schickt CAPTCHA per DM (Matheaufgabe mit größerem Zahlenraum)
5. Richtig → `Unverified` weg, `Member`-Rolle drauf

**Bei gesperrten DMs:** Bot zeigt Anleitung wie man DMs aktiviert.

**3 Fehlversuche** → User wird automatisch gekickt.

**Einstellungen:**
```yaml
captcha-timeout: 300        # Sekunden bis CAPTCHA abläuft
max-captcha-attempts: 3     # Fehlversuche vor Kick
```

---

## Anti-Alt-Account-Check

Neue Member werden auf verdächtig junges Account-Alter geprüft. Accounts die jünger als das konfigurierte Minimum sind, werden automatisch gekickt und erhalten eine DM mit dem Hinweis.

```yaml
min-account-age-days: 7     # Mindest-Kontoalter in Tagen (0 = deaktiviert)
```

---

## Raid-Schutz

Bei einem plötzlichen Massen-Join (z.B. Raid) erkennt das Modul die ungewöhnliche Aktivität und kann automatisch reagieren:

- Alle neu joinenden Member bekommen bis zur manuellen Freigabe den Beitritt verweigert oder werden direkt gekickt
- Im `alert`-Channel erscheint eine Benachrichtigung
- Konfigurierbar über Join-Rate-Schwellenwert

```yaml
raid-protection-enabled: true
raid-join-threshold: 10     # Joins innerhalb des Zeitfensters für Alert
raid-time-window: 10        # Zeitfenster in Sekunden
raid-action: "kick"         # "kick" oder "alert" (nur benachrichtigen)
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
