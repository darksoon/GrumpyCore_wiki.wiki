# Rollen auf Zeit (`temproles`)

> 🇬🇧 [English version](GrumpyTempRoles-EN)

Rollen befristet vergeben: Grumpy gibt die Rolle sofort und nimmt sie nach Ablauf automatisch wieder weg – auch wenn der Bot zwischendurch offline war.

| | |
|---|---|
| Addon-Schalter | `addons.temproles` in `config.yml` |
| Einstellungen | keine YAML – aktive Zuweisungen liegen in der Datenbank |
| Dashboard | ja – Mitglieder & Moderation → Rollen auf Zeit |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- „VIP für eine Woche“ als Gewinn einer Verlosung.
- Event-Rolle für ein Wochenende.
- Probezeit-Rolle für neue Team-Mitglieder.

Unabhängig vom Tempban-System der [Moderation](GrumpyMod).

## Einrichten

### Im Dashboard

**Mitglieder & Moderation → Rollen auf Zeit**: Liste aller laufenden Zuweisungen mit „Läuft ab“. Über **Rolle vergeben / verlängern** Mitglied, Rolle und Dauer wählen; über das Entfernen-Symbol eine Rolle sofort entziehen. Es gelten dieselben Regeln wie bei `/temprole`.

![Rollen auf Zeit mit Ablaufdatum](images/dashboard/temp-rollen.webp)

*Beispieldaten: Rollen auf Zeit mit Ablaufdatum*

### Per Befehl

```
/temprole add user:@Name role:@VIP duration:7d reason:Gewinnspiel
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/temprole add user role duration [reason]` | Rollen verwalten | Vergibt die Rolle für die angegebene Dauer. Läuft schon eine Temp-Zuweisung derselben Rolle, wird sie **verlängert** (neues Ende = jetzt + Dauer). |
| `/temprole list [user]` | Rollen verwalten | Laufende Temp-Rollen (bis zu 25), optional gefiltert auf ein Mitglied, mit Restlaufzeit. |
| `/temprole remove user role` | Rollen verwalten | Entzieht die Temp-Rolle sofort. |

### Dauer-Format

`30m`, `2h`, `1d`, kombinierbar wie `1d12h`; eine reine Zahl zählt als Minuten. Maximum: **365 Tage**.

## Einstellungen

Keine YAML. Pro Zuweisung speichert Grumpy: Mitglied, Rolle, Ablaufzeitpunkt, Grund und ob sie noch aktiv ist. Ein Hintergrundlauf prüft **jede Minute** und beim Start auf abgelaufene Rollen. Schlägt das Entfernen fehl (z. B. fehlende Rechte), versucht Grumpy es mit wachsendem Abstand erneut (bis zu stündlich).

### Welche Rollen gehen?

Grumpy lehnt die Vergabe ab, wenn die Rolle …

- `@everyone` oder von einer Integration verwaltet ist,
- über Grumpys höchster Rolle liegt oder Grumpy „Rollen verwalten“ fehlt,
- gleich hoch oder höher als deine eigene höchste Rolle ist (Serverinhaber ausgenommen),
- gefährliche Rechte hat (z. B. Administrator, Server/Rollen/Kanäle verwalten, Bannen, Kicken, Moderieren) oder Dashboard-Zugriff gibt – das dürfen nur Administratoren und der Inhaber.

Außerdem wird eine Rolle, die das Mitglied **dauerhaft** besitzt, nicht still in eine befristete umgewandelt – Grumpy meldet dann einen Fehler.

### Verlassen und Wiederkommen

Verlässt ein Mitglied den Server und kommt zurück (mit aktiven Sticky Roles aus [Willkommen](GrumpyWelcome)), läuft eine noch gültige Temp-Rolle weiter und endet zum ursprünglichen Zeitpunkt. Ist sie inzwischen abgelaufen oder wurde sie entzogen, kommt sie nicht zurück.

## Beispiele

### Szenario: Gewinn einer Verlosung

Nach `/giveaway end` bekommt der Gewinner `/temprole add user:@Gewinner role:@VIP duration:30d reason:Giveaway Juli`. Nach 30 Tagen entfernt Grumpy die Rolle automatisch.

### Szenario: Verlängern

Nochmals `/temprole add user:@Gewinner role:@VIP duration:7d` – die Zuweisung läuft jetzt 7 Tage ab heute.

## Häufige Probleme

**„Rolle zu hoch“** – Grumpys Rolle in den Servereinstellungen über die Zielrolle ziehen.

**„Rolle hat gefährliche Rechte“** – Nur Administratoren und der Serverinhaber dürfen solche Rollen befristet vergeben.

**„Rolle bereits dauerhaft vergeben“** – Das Mitglied hat die Rolle schon ohne Befristung. Erst regulär entfernen, dann befristet vergeben.

**„Ungültige Dauer“ / „zu lang“** – Format prüfen (`2h`, `1d`), maximal 365 Tage.

## Siehe auch

- [Moderation](GrumpyMod) – Tempban und Timeout
- [Verlosungen](GrumpyGiveaways)
- [Rechtemodell](Permissions)
- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
