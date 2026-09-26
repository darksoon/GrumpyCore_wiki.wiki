# Embed-Builder (`embed`)

> 🇬🇧 [English version](GrumpyEmbed-EN)

Embeds interaktiv bauen, ohne JSON von Hand zu schreiben: `/embed build` öffnet ein privates Bearbeitungsfenster mit Buttons und Formularen und einer Live-Vorschau. Fertig? **Senden** – das Embed erscheint im aktuellen Kanal.

| | |
|---|---|
| Addon-Schalter | `addons.embed` in `config.yml` |
| Einstellungen | keine – Entwürfe liegen nur im Speicher (30 Minuten) |
| Dashboard | ja – Inhalte & Automationen → Inhalte erstellen → Tab „Embed senden“ |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Regeln, Infos oder Ankündigungen als sauberes Embed posten.
- Embed-JSON für [Eigene Befehle](GrumpyCommands) (`/cc add type:embed`) erzeugen.
- Ein vorhandenes JSON importieren, anpassen und erneut senden.

## Einrichten

### Im Dashboard

**Inhalte & Automationen → Inhalte erstellen → Embed senden**: Kanal wählen, Titel, Beschreibung, Farbe, Link, Autor, Footer, Vorschaubild, großes Bild, Felder (mit „Nebeneinander anzeigen“) und Zeitstempel ausfüllen. Rechts siehst du eine Vorschau im Discord-Look; **Senden** postet das Embed.

![„Inhalte erstellen“ → Embed senden, mit Vorschau](images/dashboard/erstellen-embed.webp)

*Beispieldaten: „Inhalte erstellen“ → Embed senden, mit Vorschau*

### Per Befehl

1. In den Zielkanal gehen und `/embed build` ausführen.
2. Mit den Buttons die Teile füllen (siehe unten). Die Vorschau aktualisiert sich nach jeder Eingabe.
3. **Senden** – das Embed wird im Kanal gepostet, das Bearbeitungsfenster schließt sich.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/embed build` | Server verwalten | Startet einen leeren Builder (verwirft einen älteren, nicht gesendeten Entwurf). |
| `/embed from-json json` | Server verwalten | Startet den Builder mit einem vorhandenen Embed-JSON (wird geprüft, bevor es übernommen wird). |

### Buttons im Builder

| Button | Inhalt |
|---|---|
| 📝 Titel & Text | Titel, Beschreibung, Farbe (Hex, z. B. `#5865F2`), Link (URL) |
| 👤 Autor | Name, Icon-URL, Link |
| 🦶 Footer | Text, Icon-URL |
| 🖼️ Bilder | Thumbnail (klein rechts oben), Bild (groß unten) |
| Feld + / Feld - | Feld hinzufügen (Name, Wert, nebeneinander ja/nein) bzw. letztes entfernen |
| JSON importieren | vorhandenes Embed-JSON einfügen |
| Senden | postet das Embed im aktuellen Kanal |
| JSON exportieren | zeigt das JSON (kompatibel mit `/cc add type:embed`) |
| Abbrechen | verwirft den Entwurf |

## Einstellungen

Keine YAML und keine Datenbank. Grenzen:

| Regel | Wert |
|---|---|
| Felder pro Embed | max. 25 |
| Gesamtlänge | max. 6000 Zeichen (Discord-Limit) – darüber ist Senden gesperrt |
| Sitzung | eine pro Person, verfällt nach 30 Minuten ohne Aktivität |
| URLs | nur `http(s)://` |
| Autor-Icon/-Link | nur zusammen mit einem Autor-Namen |
| Footer-Icon | nur zusammen mit einem Footer-Text |

Platzhalter wie `%guild_name%` oder `%user_mention%` werden in der Vorschau und beim Senden ersetzt.

## Beispiele

### Szenario: Regel-Embed als eigener Befehl

1. `/embed build`, Titel „📜 Regeln“, Text mit den Regeln, Farbe `#ED4245`.
2. **JSON exportieren** und kopieren.
3. `/cc add name:regeln type:embed response:<JSON>` – jetzt ruft jeder die Regeln mit `/cmd name:regeln` ab.

> `/cc` und [Trigger](GrumpyTriggers) nutzen vom JSON nur `title`, `description` und `color`.

### Szenario: Bestehendes Embed überarbeiten

`/embed from-json json:{"title":"Alt","description":"…"}` → Änderungen vornehmen → **Senden**.

## Häufige Probleme

**„Sitzung abgelaufen oder ersetzt“** – 30 Minuten ohne Aktivität, oder du hast einen neueren Builder geöffnet. Neu starten mit `/embed build`.

**„Das Embed ist zu groß“** – Titel, Text und Felder zusammen über 6000 Zeichen. Kürzen.

**„In diesem Kanal kann der Bot nicht senden“** – Grumpy fehlen im Kanal die Rechte „Nachrichten senden“ / „Links einbetten“.

**URL wird abgelehnt** – Nur vollständige `https://…`-Adressen.

## Siehe auch

- [Eigene Befehle](GrumpyCommands)
- [Ankündigungen](GrumpyAnnouncements)
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
