# Welcome

Zuständig für Willkommens- und Leave-Nachrichten, Verifizierung mit CAPTCHA, Raid-Schutz, Boost-Ankündigungen
und Sticky Roles.

---

## Modi: Banner · Embed · Text

**Join** unterstützt `embed` und `banner`, **Leave** unterstützt zusätzlich `text`:

| Modus | Beschreibung |
|---|---|
| `banner` | Canvas-gerendertes Bild, eigene Farben, optionaler Hintergrund (Cover-Fit, beliebiges Seitenverhältnis) |
| `embed` | Voll konfigurierbarer Discord-Embed (Titel, Beschreibung, Farbe, Thumbnail, Footer, Timestamp) |
| `text` *(nur Leave)* | Zufällige Text-Nachricht aus einer Liste |

**Ziel-Channel** kommt aus `channels.welcome` in `configs/config.yml` (NICHT aus der Modul-YAML) — derselbe
Channel für Join, Leave und Boost.

**In `configs/modules/welcome.yml`:**

```yaml
join:
  enabled: true
  mode: banner                # embed | banner
  contentMessage: "%user_mention% Willkommen auf **%guild_name%**!"
  embed:
    title: "Welcome to %guild_name%!"
    description: "Hey %user_mention%, glad you made it.\nYou are member **#%guild_members%**."
    color: "#57F287"
    thumbnail: "%user_avatar%"
    footer:
      text: "Joined %now_relative%"
    timestamp: true
  banner:
    backgroundColor: "#1a1a2e"
    accentColor: "#ff6b35"
    textColor: "#ffffff"
    backgroundUrl: ""         # eigenes Hintergrundbild (https://...), leer = Farbverlauf
    label: "· WELCOME ·"

leave:
  enabled: true
  mode: banner                # text | embed | banner
  messages:
    - "👋 **%user_name%** hat den Server verlassen."
    - "👋 **%user_name%** ist gegangen."
  embed:
    title: "Auf Wiedersehen 👋"
    description: "**%user_name%** hat den Server verlassen."
    color: "#ED4245"
  banner:
    backgroundColor: "#2a1a1a"
    accentColor: "#ed4245"
    textColor: "#ffffff"
    label: "· GOODBYE ·"
    subText: "Auf Wiedersehen!"
```

Platzhalter (`%user_mention%`, `%guild_name%`, `%user_avatar%`, `%guild_members%` usw.) werden in Text-,
Embed- und Banner-Feldern ersetzt.

---

## Verifizierung

**Ablauf:**
1. Neuer Member joined → bekommt `roles.unverified` (aus `configs/config.yml`)
2. Im `channels.verify`-Channel hängt ein **dauerhaftes** Panel mit Button, wird beim Bot-Start automatisch
   neu gepostet falls die gespeicherte Nachricht fehlt
3. User klickt den Button
4. Bot schickt CAPTCHA per DM — Standard ist ein **Bild-CAPTCHA**, alternativ `math` (Matheaufgabe als Text)
5. Richtig beantwortet → `unverified`-Rolle weg, `roles.member`-Rolle drauf

**Bei gesperrten DMs:** Bot zeigt eine Anleitung, wie man DMs für den Server aktiviert.

**Fehlversuche/Timeout:** `maxAttempts` (Default 3), `timeoutSeconds` (Default 300). Was danach passiert,
steuert `failAction`: `kick` (Default), `ban` oder `nothing`.

```yaml
verification:
  enabled: true
  logChannelId: "0"           # optional, Verify-Events extra protokollieren
  captcha:
    type: image                # image | math
    timeoutSeconds: 300
    maxAttempts: 3
    sessionCooldownSeconds: 60
  panel:
    embed:
      title: "✅ Verifizierung"
      description: "Willkommen! Klicke unten, um dich zu verifizieren."
      color: "#5865F2"
    buttonLabel: "Regeln akzeptieren & Verifizieren"
    buttonStyle: "Primary"
    buttonEmoji: "📜"
  failAction: kick
```

---

## Schutz vor Fake-/Alt-Accounts & Raid-Schutz

Blockiert den Verify-Start schon **vor** dem CAPTCHA:

```yaml
verification:
  protection:
    minAccountAgeDays: 7           # 0 = deaktiviert
    requireAvatar: false           # true = Accounts ohne eigenes Profilbild ablehnen
    blockedUsernamePatterns: []    # Regex-Muster für gesperrte Namen
    raid:
      enabled: true
      joinThreshold: 5             # ab X Joins ...
      windowSeconds: 30            # ... innerhalb von Y Sekunden ...
      lockdownSeconds: 600         # ... löst Z Sekunden Lockdown aus
      onJoinDuringLockdown: nothing  # nothing | kick | ban
```

Lockdown manuell beenden: `/welcome clear-lockdown`.

---

## Boost-Ankündigungen

Startet ein Mitglied das Boosten des Servers, postet der Bot **einmalig** eine Danke-Nachricht im
Welcome-Channel. Das ist etwas anderes als der reine Boost-**Zähler** im [Serverstats-Modul](GrumpyServerstats)
(zeigt nur "aktuell X Boosts" als Channel-Name) — hier geht's um die konkrete Nachricht direkt beim Ereignis.

```yaml
boost:
  enabled: true
  embed:
    title: "💜 Neuer Boost!"
    description: "%user_mention% hat **%guild_name%** geboostet! Danke für die Unterstützung!"
    color: "#F47FFF"
    thumbnail: "%user_avatar%"
    timestamp: true
```

Postet nichts, wenn `channels.welcome` nicht gesetzt ist (kein Fehler, einfach still übersprungen).

---

## Sticky Roles — Rollen bei Rejoin automatisch zurückbekommen

Verlässt jemand den Server und tritt später wieder bei, bekommt er seine vorherigen Rollen **automatisch
zurück**, ohne dass ein Mod sie manuell neu vergeben muss.

**Wird NICHT wiederhergestellt:**
- `@everyone` (hat sowieso jeder)
- **Managed Rollen** (von einer Integration/einem anderen Bot verwaltet, z.B. Twitch-Sub-Rolle) — die vergibt
  die jeweilige Integration selbst neu
- Inzwischen gelöschte Rollen
- Rollen, die höher stehen als die höchste Rolle des Bots selbst (Discord verbietet das grundsätzlich) — nur
  diese eine Rolle wird übersprungen, der Rest trotzdem wiederhergestellt

**Zeitfenster:** Nur innerhalb von `maxAgeDays` (Standard 30 Tage) nach dem Verlassen. Danach gilt die
Rollen-Historie als zu alt/nicht mehr passend.

```yaml
stickyRoles:
  enabled: true
  maxAgeDays: 30
```

---

## /welcome — Admin-Commands (`Manage Guild`)

| Command | Funktion |
|---|---|
| `/welcome preview` | Welcome-Embed/-Banner mit deinem eigenen Avatar |
| `/welcome preview-leave` | Zufällige Leave-Nachricht |
| `/welcome preview-verify` | Verify-Panel-Vorschau |
| `/welcome preview-captcha` | Beispiel-Bild-CAPTCHA |
| `/welcome setup-verify` | Postet das Verify-Panel neu und speichert die Nachrichten-ID |
| `/welcome force-verify <user>` | Überspringt das CAPTCHA, verifiziert sofort |
| `/welcome reset <user>` | Setzt aktive CAPTCHA-Session/Cooldown eines Users zurück |
| `/welcome clear-lockdown` | Beendet eine aktive Raid-Lockdown manuell |
| `/welcome set-channel feature:verify-log channel:<#channel>` | Setzt den Verify-Log-Channel |
| `/welcome toggle feature:<join\|leave\|verification> enabled:<bool>` | Schaltet ein Feature an/aus |
| `/welcome show` | Zeigt eine Zusammenfassung der aktuellen Einstellungen |
| `/welcome reload` | Lädt `configs/modules/welcome.yml` neu |

→ Siehe auch [[Preview-Commands]]
