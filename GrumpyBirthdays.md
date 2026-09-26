# Geburtstage (`birthdays`)

> 🇬🇧 [English version](GrumpyBirthdays-EN)

Mitglieder tragen ihren Geburtstag ein. Am Tag selbst postet Grumpy einen Glückwunsch und vergibt auf Wunsch eine Geburtstagsrolle.

| | |
|---|---|
| Addon-Schalter | `addons.birthdays` in `config.yml` |
| Einstellungen | `configs/modules/birthdays.yml` (im Dashboard: Module → Geburtstage) |
| Dashboard | ja – Mitglieder & Moderation → Geburtstage (Liste, Einträge entfernen) |
| Kanäle/Rollen aus config.yml | keine – Kanal und Rolle stehen in der Modul-YAML |

## Wofür

- Jedes Mitglied speichert Tag und Monat (ohne Jahr) mit `/birthday set`.
- Am Geburtstag postet Grumpy die Glückwunsch-Nachricht im eingestellten Kanal und gibt die Geburtstagsrolle.
- Am Folgetag nimmt Grumpy die Rolle automatisch wieder weg.
- Maßgeblich ist der Kalendertag in **UTC**. Grumpy prüft stündlich, ein Neustart um Mitternacht lässt also keinen Geburtstag ausfallen. Jeder Geburtstag wird pro Jahr nur einmal gefeiert.
- Wer am **29.02.** Geburtstag hat, wird nur in Schaltjahren gefeiert.

## Einrichten

### Im Dashboard

1. Hauptserver wählen → **Module → Geburtstage**.
2. **Kanal** für Glückwünsche wählen (leer = kein Post).
3. Optional **Geburtstagsrolle** wählen (leer = keine Rolle).
4. **Glückwunsch-Text** anpassen und speichern.

![Geburtstagsliste, nächster zuerst](images/dashboard/geburtstage.webp)

*Beispieldaten: Geburtstagsliste, nächster zuerst*

Unter **Mitglieder & Moderation → Geburtstage** siehst du alle eingetragenen Geburtstage, sortiert nach dem nächsten („heute 🎂“, „morgen“, „in N Tagen“). Mit „Server verwalten“ kannst du dort Einträge löschen.

### Per Befehl

1. In `configs/modules/birthdays.yml` `channelId`, optional `roleId` und `message` eintragen.
2. `/birthday reload` lädt die Datei ohne Neustart neu.
3. Grumpys Rolle muss über der Geburtstagsrolle stehen, damit er sie vergeben kann.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/birthday set date` | Alle | Speichert deinen Geburtstag. Format `TT.MM`, z. B. `24.12` (auch `24-12` oder `24/12`). Überschreibt einen früheren Eintrag. |
| `/birthday remove` | Alle | Löscht deinen eigenen Eintrag. |
| `/birthday upcoming` | Alle | Geburtstage der nächsten 30 Tage (nur für dich sichtbar). |
| `/birthday reload` | „Server verwalten“ | Lädt `birthdays.yml` neu. |

## Einstellungen

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | **Geburtstage aktiv** – aus = keine Posts und keine Rolle. |
| `channelId` | `""` | **Kanal** für die Glückwunsch-Nachricht. Leer = es wird nichts gepostet. |
| `roleId` | `""` | **Geburtstagsrolle** – wird für den Geburtstag (UTC-Tag) vergeben und am Folgetag entfernt. Leer = keine Rolle. Eine neu eingetragene Rolle muss unter deiner höchsten Rolle liegen und darf keine Team-Rechte haben (außer du bist Administrator). |
| `message` | `🎉 Happy Birthday {{user}}! 🎂` | **Glückwunsch-Text**. `{{user}}` (mit doppelten geschweiften Klammern) wird durch eine Erwähnung ersetzt – der einzige Platzhalter. Beispiel: `🎉 Alles Gute, {{user}}!` Der Text pingt nur das Geburtstagskind; `@everyone`, `@here` und Rollen im Text lösen keinen Ping aus. |

Gespeichert wird pro Mitglied und Server: Monat, Tag und das Jahr des letzten Glückwunschs.

## Beispiele

### Szenario: Glückwunsch mit Rolle

```yaml
enabled: true
channelId: "123456789012345678"   # #allgemein
roleId: "234567890123456789"      # Rolle „Geburtstagskind 🎂“
message: "🎉 Alles Gute zum Geburtstag, {{user}}! Heute gibt's Kuchen für alle. 🎂"
```

Ein Mitglied gibt `/birthday set date:03.07` ein. Am 3. Juli (UTC) erscheint der Glückwunsch in `#allgemein`, das Mitglied hat einen Tag lang die Rolle „Geburtstagskind 🎂“.

### Szenario: Nur Rolle, kein Post

`channelId` leer lassen, `roleId` setzen. Geburtstagskinder bekommen still die Rolle – praktisch, wenn die Rolle farbig in der Mitgliederliste hervorgehoben ist.

## Häufige Probleme

**Kein Glückwunsch erschienen** – `channelId` ist leer oder Grumpy darf im Kanal nicht schreiben. Der Tag gilt trotzdem als erledigt; ein Nachholen im selben Jahr gibt es nicht.

**Glückwunsch kommt „zu früh“ oder „zu spät“** – Grumpy rechnet in UTC. In Deutschland beginnt der Geburtstag für Grumpy um 01:00 bzw. 02:00 Uhr (Sommerzeit).

**Name erscheint nicht im Text** – Der Platzhalter lautet `{{user}}` mit doppelten Klammern. Ein Platzhalter für das Alter existiert nicht, weil kein Geburtsjahr gespeichert wird.

**Rolle wird nicht vergeben** – Grumpys höchste Rolle muss über der Geburtstagsrolle stehen, und er braucht „Rollen verwalten“. Außerdem vergibt Grumpy keine Rolle mit Team-Rechten oder Dashboard-Zugriff – das wird vor jeder Vergabe erneut geprüft (Log: `[birthdays] role … not granted`).

**„Ungültiges Datum“** – Nur `TT.MM` ist erlaubt, z. B. `05.11`. Ein Jahr darf nicht dabei sein.

## Siehe auch

- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Rechtemodell](Permissions)
