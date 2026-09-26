# Einladungen (`invites`)

> 🇬🇧 [English version](GrumpyInvites-EN)

Grumpy erkennt bei jedem Beitritt, über welchen Einladungslink jemand gekommen ist, zählt pro Einlader mit und vergibt ab einer bestimmten Zahl Belohnungsrollen.

| | |
|---|---|
| Addon-Schalter | `addons.invites` in `config.yml` |
| Einstellungen | `configs/modules/invites.yml` (im Dashboard: Module → Einladungen) |
| Dashboard | ja – Mitglieder & Moderation → Einladungen (Rangliste, Bonus-Einladungen) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- **Wer bringt neue Leute?** Rangliste der Einlader.
- **Belohnen:** Rolle ab z. B. 5 oder 25 Einladungen.
- **Transparenz:** optionaler Log-Kanal „X ist beigetreten – eingeladen von Y“.

Erfasst wird nur auf dem Hauptserver (`guildId`). Bots werden nicht mitgezählt.

### Wie gezählt wird

Grumpy merkt sich beim Start alle Einladungen mit ihren Nutzungszählern. Tritt jemand bei, vergleicht er die Zähler und findet so den benutzten Link. Neue und gelöschte Einladungen werden laufend nachgeführt.

| Wert | Bedeutung |
|---|---|
| **Regulär** | Beitritte über die Einladungen dieser Person, die noch auf dem Server sind und nicht „verdächtig“ waren. |
| **Bonus** | Von Admins manuell gutgeschriebene (oder abgezogene) Einladungen. |
| **Gesamt** | Regulär + Bonus – zählt für Rangliste und Belohnungsrollen. |
| **Wieder verlassen** | Eingeladene, die den Server verlassen haben (zählen nicht mehr). |
| **Verdächtig (neuer Account)** | Konto war beim Beitritt jünger als `fakeThresholdDays` Tage – wird protokolliert, zählt aber nicht. |

Beitritte über den **Vanity-Link** (eigene Server-URL) werden erkannt, aber keinem Einlader zugeordnet. Beitritte, die sich nicht zuordnen lassen (z. B. über Server-Discovery), erscheinen als „nicht ermittelbar“.

**Belohnungsrollen** werden vergeben, sobald die Gesamtzahl die Schwelle erreicht – beim nächsten Beitritt über einen Link dieser Person oder bei einer Bonus-Gutschrift. Sie werden **nie automatisch entzogen**. Vor jeder Vergabe prüft Grumpy erneut: keine Rolle mit Team-Rechten oder Dashboard-Zugriff, keine verwaltete Rolle, nichts über Grumpys höchster Rolle.

## Einrichten

### Im Dashboard

1. **Module → Einladungen** öffnen (nur auf dem Hauptserver bearbeitbar): Schwelle für „verdächtig neu“, Log-Kanal und Belohnungsrollen eintragen.
2. Unter **Mitglieder & Moderation → Einladungen** siehst du die Rangliste (Echt, Bonus, Gesamt) und kannst Bonus-Einladungen vergeben (positiv = gutschreiben, negativ = abziehen, max. ±10 000). Dir selbst kannst du dort keinen positiven Bonus gutschreiben (außer als Serverinhaber).
3. Neu eingetragene Belohnungsrollen müssen unter deiner höchsten Rolle liegen und dürfen keine Team-Rechte haben (außer du bist Administrator) – sonst wird nicht gespeichert.

![Einladungs-Rangliste mit echten und Bonus-Einladungen](images/dashboard/einladungen.webp)

*Beispieldaten: Einladungs-Rangliste mit echten und Bonus-Einladungen*

### Per Befehl

1. `configs/modules/invites.yml` bearbeiten.
2. `/invites reload` ausführen – die Datei wird ohne Neustart neu eingelesen.

> Grumpy braucht **Server verwalten**, um die Einladungsliste lesen zu können, und für Belohnungsrollen **Rollen verwalten** (Rollen unter Grumpys höchster Rolle).

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/invites stats [user]` | Alle | Statistik für dich oder ein Mitglied: Gesamt, Regulär, Bonus, Wieder verlassen, Verdächtig. |
| `/invites leaderboard [limit]` | Alle | Top-Einlader nach Gesamt (Standard 10, max. 25). |
| `/invites bonus user amount` | Server verwalten | Bonus-Einladungen gutschreiben (positiv) oder abziehen (negativ), max. ±10 000, nicht 0. Prüft danach die Belohnungsrollen. |
| `/invites reload` | Server verwalten | Liest `invites.yml` neu ein. |

## Einstellungen

Datei: `configs/modules/invites.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Invite-Tracking aktiv. |
| `fakeThresholdDays` | `7` | **Verdächtig neu, wenn Konto jünger als (Tage)**. 0–365, 0 = aus. Solche Beitritte zählen nicht für Rangliste und Belohnungen. |
| `logChannelId` | `""` | Log-Kanal für „X ist beigetreten – eingeladen von Y“. Leer = nichts posten. |
| `rewardRoles[].invites` | – | Benötigte Einladungen (Gesamt), ab 1. |
| `rewardRoles[].roleId` | – | Rolle, die dann vergeben wird. |

## Beispiele

### Szenario: Werber-Rollen

```yaml
fakeThresholdDays: 14
logChannelId: "555555555555555555"
rewardRoles:
  - invites: 5
    roleId: "666666666666666666"    # „Werber“
  - invites: 25
    roleId: "777777777777777777"    # „Botschafter“
```

Frisch erstellte Konten (unter 14 Tage) werden im Log markiert: „⚠️ neuer Account – zählt nicht für Belohnungen“.

### Szenario: Einladungen aus einer Partner-Aktion nachtragen

Ein Mitglied hat 10 Leute über einen alten, gelöschten Link eingeladen:

```
/invites bonus user:@Mira amount:10
```

## Häufige Probleme

**Alle Beitritte erscheinen als „nicht ermittelbar“** – Grumpy fehlt „Server verwalten“, dann kann er die Einladungsliste nicht lesen. Recht geben und Bot neu starten.

**Einlader bekommt keine Rolle** – Gesamt noch unter der Schwelle, der Beitritt war „verdächtig“, Grumpy fehlt „Rollen verwalten“, oder die Rolle liegt über Grumpys höchster Rolle bzw. ist eine verwaltete Rolle.

**Zahlen sinken** – Wer den Server verlässt, zählt nicht mehr als „Regulär“. Das ist Absicht.

**Einladungen vor der Einrichtung fehlen** – Gezählt wird erst ab dem Moment, in dem das Modul läuft. Alte Werte kannst du per Bonus nachtragen.

## Siehe auch

- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Willkommen & Verifizierung](GrumpyWelcome)
- [Level & XP](GrumpyLeveling)
