# Verlosungen (`giveaways`)

> 🇬🇧 [English version](GrumpyGiveaways-EN)

Zeitgesteuerte Verlosungen mit Teilnahme-Schaltfläche, automatischer Ziehung und erneuter Auslosung.

| | |
|---|---|
| Addon-Schalter | `addons.giveaways` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | ja – Verwalten → Verlosungen (starten, vorzeitig beenden, neu auslosen) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Du startest eine Verlosung mit Preis, Dauer, Anzahl Gewinner und optionaler Pflichtrolle.
- Mitglieder nehmen per Schaltfläche teil; ein zweiter Klick zieht die Teilnahme zurück.
- Zum Ende zieht Grumpy zufällig die Gewinner, aktualisiert die Nachricht und verkündet sie. Gibt es weniger Teilnehmer als Gewinnerplätze, gewinnen alle Teilnehmer.
- Mit einer erneuten Auslosung ziehst du neue Gewinner aus denselben Teilnehmern (frühere Gewinner sind nicht ausgeschlossen).

Die Ablaufprüfung läuft alle 30 Sekunden. Verlosungen, die während eines Neustarts fällig wurden, werden danach sofort ausgelost.

## Einrichten

### Im Dashboard

**Verwalten → Verlosungen** zeigt laufende und beendete Verlosungen mit Teilnehmerzahl, Ende und wer sie gestartet hat.

![Verlosungen: neue Verlosung, laufende und beendete](images/dashboard/verlosungen.webp)

*Beispieldaten: Verlosungen: neue Verlosung, laufende und beendete*

- **Neue Verlosung:** Kanal, **Preis**, **Anzahl Gewinner** (1–20), **Ende** (Datum/Uhrzeit) und optional **Nur mit Rolle** ausfüllen, erstellen.
- **Jetzt beenden:** zieht sofort die Gewinner.
- **Neu auslosen:** bei beendeten Verlosungen, zieht neue Gewinner.

Jede Aktion fragt vorher nach einer Bestätigung und landet im Audit-Log.

### Per Befehl

Keine Einrichtung nötig. `/giveaway start` im gewünschten Kanal (oder mit `channel`) ausführen.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/giveaway start duration prize [winners] [required-role] [channel]` | „Server verwalten“ (und Schreibrecht im Zielkanal) | Startet die Verlosung. `duration` z. B. `30m`, `1h`, `3d`, `1d12h` (reine Zahl = Minuten, max. 366 Tage). `winners` 1–20, Standard 1. `required-role`: nur Mitglieder mit dieser Rolle können teilnehmen. `channel`: Text- oder Ankündigungskanal, Standard der aktuelle. |
| `/giveaway end id` | „Server verwalten“ | Beendet eine laufende Verlosung sofort und zieht die Gewinner. `id` per Autovervollständigung (Preis). |
| `/giveaway reroll id` | „Server verwalten“ | Lost für eine beendete Verlosung neue Gewinner aus. Die Autovervollständigung zeigt die letzten beendeten. |
| `/giveaway list` | „Server verwalten“ | Listet laufende Verlosungen mit Kanal, Restzeit und Kurz-ID (nur für dich sichtbar). |
| Schaltfläche „Teilnehmen“ | Alle (ggf. mit Pflichtrolle) | Teilnahme an- bzw. abmelden. |

„Server verwalten“ ist die Standard-Freigabe des Befehls in Discord; du kannst sie unter **Servereinstellungen → Integrationen** anpassen.

## Einstellungen

Das Modul hat keine YAML. Pro Verlosung speichert Grumpy in der Datenbank:

| Feld | Bedeutung |
|---|---|
| Preis | Text, max. 256 Zeichen (Dashboard: 200) |
| Kanal / Nachricht | Wo die Verlosung gepostet ist |
| Anzahl Gewinner | 1–20 |
| Pflichtrolle | Optional, ohne sie ist keine Teilnahme möglich |
| Gestartet von | Wer die Verlosung angelegt hat |
| Ende | Zeitpunkt der Ziehung |
| Status | läuft / beendet / neu ausgelost |
| Teilnehmer | Ein Eintrag pro Mitglied |

## Beispiele

### Szenario: Wochenend-Verlosung für Booster

```
/giveaway start duration:2d prize:Nitro Classic winners:1 required-role:@Server Booster channel:#gewinnspiele
```

Nur Booster können teilnehmen. Nach zwei Tagen zieht Grumpy den Gewinner und pingt ihn.

### Szenario: Gewinner meldet sich nicht

Nach der Ziehung meldet sich der Gewinner nicht. `/giveaway reroll id:Nitro Classic` (aus der Autovervollständigung wählen) zieht einen neuen Gewinner – oder im Dashboard **Neu auslosen**.

## Häufige Probleme

**„Ungültige Dauer“** – Format wie `90m`, `2h`, `1d12h` verwenden; mehr als 366 Tage sind nicht erlaubt.

**Mitglied kann nicht teilnehmen** – Die Verlosung hat eine Pflichtrolle, die dem Mitglied fehlt. Grumpy sagt ihm das per versteckter Antwort.

**Verlosung taucht bei `/giveaway end` nicht auf** – Sie ist schon beendet. Für beendete Verlosungen gibt es nur `/giveaway reroll`.

**Nachricht konnte nicht gepostet werden** – Grumpy fehlen im Zielkanal Rechte („Nachrichten senden“, „Links einbetten“). Die Verlosung wird dann gar nicht angelegt.

## Siehe auch

- [Events](GrumpyEvents)
- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
