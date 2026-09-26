# News (`news`)

> 🇬🇧 [English version](GrumpyNews-EN)

Berechtigte Nutzer schreiben Grumpy eine Direktnachricht und werden Schritt für Schritt durch einen News-Post geführt. Grumpy postet das Ergebnis als Embed im News-Kanal.

| | |
|---|---|
| Addon-Schalter | `addons.news` in `config.yml` |
| Einstellungen | `configs/modules/news.yml` (im Dashboard: Module → News) |
| Dashboard | ja – nur die Einstellungen (Module → News); gepostet wird per DM |
| Kanäle/Rollen aus config.yml | `channels.news` (Zielkanal, Pflicht) |

## Wofür

Strukturierte News mit Titel, Text und optionalem Bild – ohne Slash-Befehl, ohne Embed-JSON und ohne dass die Autoren Schreibrechte im News-Kanal brauchen. Ist der News-Kanal ein **Ankündigungskanal**, veröffentlicht Grumpy den Post automatisch auch an folgende Server (Crosspost).

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen**: Setze den Kanal **News** (`channels.news`).
2. **Module → News**: Trage unter „Berechtigte Nutzer (IDs)“ die Discord-User-IDs ein, die posten dürfen. Optional Reaktionen und Zeitlimit anpassen.

User-ID holen: Discord → Einstellungen → Erweitert → Entwicklermodus an → Rechtsklick auf den Nutzer → „ID kopieren“.

### Per Befehl

Es gibt keinen Slash-Befehl. Den Kanal kannst du auch mit `/settings channel` setzen (siehe [Einstellungen](GrumpySettings)); die berechtigten Nutzer stehen in `configs/modules/news.yml`.

### Ablauf in der DM

1. Schreib Grumpy per DM das Wort **`news`**. (Andere DMs ohne laufende Sitzung ignoriert Grumpy.)
2. Grumpy fragt nach dem **Titel** (max. 256 Zeichen).
3. Dann nach dem **Inhalt** (max. 4000 Zeichen).
4. Dann nach einem **Bild**: direkte `https://`-URL auf `.png`, `.jpg`/`.jpeg`, `.gif` oder `.webp` – oder `skip` / `nein` / `no`.
5. Grumpy zeigt eine **Vorschau** und fragt, ob gepostet werden soll: `ja`/`j`/`yes`/`y` postet, `nein`/`n`/`no` verwirft.
6. `abbrechen` oder `cancel` bricht in jedem Schritt ab.

`@everyone` und `@here` im Titel oder Text werden entschärft und pingen niemanden. Der Post bekommt die konfigurierten Reaktionen und im Footer den Namen des Autors.

## Befehle

Keine Slash-Befehle. Steuerung nur über die DM-Schlüsselwörter:

| Eingabe (DM) | Wer darf | Was passiert |
|---|---|---|
| `news` | Nutzer in `adminIds` | Startet eine neue News-Sitzung |
| `abbrechen` / `cancel` | laufende Sitzung | Bricht die Sitzung ab |
| `skip` / `nein` / `no` | Bildschritt | Post ohne Bild |
| `ja` / `nein` | Vorschau | Posten bzw. verwerfen |

## Einstellungen

Datei `configs/modules/news.yml`:

| Key | Standard | Bedeutung |
|---|---|---|
| `adminIds` | `[]` | Berechtigte Nutzer (IDs) – nur diese User-IDs dürfen per DM News posten |
| `reactions` | `["👍", "❤️", "🎉"]` | Automatische Reaktionen unter jedem News-Post |
| `sessionTimeoutSeconds` | `600` | Zeitlimit für die Eingabe (Sekunden), 30–3600. Danach verfällt die Sitzung und Grumpy sagt Bescheid. |

## Beispiele

### Szenario: Update-News mit Bild

1. Lade das Bild in einen beliebigen Discord-Kanal hoch, Rechtsklick → **Link kopieren**.
2. DM an Grumpy: `news` → Titel „Modpack-Update 1.4“ → Text mit Changelog → Bild-Link einfügen.
3. Vorschau prüfen, `ja` antworten. Der Post erscheint im News-Kanal mit 👍 ❤️ 🎉.

## Häufige Probleme

**Grumpy reagiert nicht auf die DM** – Deine User-ID steht nicht in `adminIds`, oder du hast nicht mit `news` begonnen. DMs von Grumpy müssen außerdem erlaubt sein (Server-Privatsphäre-Einstellungen).

**„News-Kanal fehlt“** – `channels.news` ist leer, zeigt auf einen gelöschten Kanal oder auf keinen Text-/Ankündigungskanal. Die Sitzung bleibt erhalten: Kanal korrigieren und erneut `ja` senden.

**Bild wird abgelehnt** – Nur direkte `https://`-Links, die auf eine Bildendung enden (Query-Parameter danach sind erlaubt).

**Sitzung abgelaufen** – Nach `sessionTimeoutSeconds` ohne Antwort verfällt der Entwurf. Mit `news` neu starten.

## Siehe auch

- [Ankündigungen](GrumpyAnnouncements) – zeitgesteuerte Nachrichten
- [Konfiguration](Configuration)
- [Einstellungs-Editor im Dashboard](Dashboard-Settings)
