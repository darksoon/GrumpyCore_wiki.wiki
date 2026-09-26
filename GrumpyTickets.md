# Tickets (`tickets`)

> 🇬🇧 [English version](GrumpyTickets-EN)

Privater Support per Ticket-Kanal: Mitglieder wählen im Panel eine Kategorie, füllen optional ein Formular aus und bekommen einen eigenen Kanal mit dem zuständigen Team. Beim Schließen entstehen Transkript, Log-Eintrag und auf Wunsch eine Bewertung.

| | |
|---|---|
| Addon-Schalter | `addons.tickets` in `config.yml` |
| Einstellungen | `configs/modules/tickets.yml` (im Dashboard: Module → Tickets) |
| Dashboard | ja – Verwalten → Tickets (Liste, Transkripte, Aktionen, Panels neu posten) |
| Kanäle/Rollen aus config.yml | `channels.support` (Fallback für den Panel-Kanal), `channels.ticket-log` (Log und Fallback für Transkripte) |

## Wofür

- **Mehrere Panels**, jedes mit bis zu 25 Kategorien (Dropdown oder Buttons).
- **Formulare** (Discord-Modal, bis zu 5 Felder) vor dem Öffnen – die Antworten stehen im Ticket und im Dashboard.
- **Team-Rollen pro Kategorie**: nur diese Rollen sehen das Ticket und dürfen es übernehmen („Claim“).
- **Transkripte** als HTML, Text oder beides, gepostet in den Transkript-Kanal.
- **Auto-Close** bei Inaktivität, **Bewertung** (1–5 Sterne) nach dem Schließen, **Wiedereröffnen**, **Verschieben** in eine andere Kategorie, **Statistik**.

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen**: `channels.support` (Panel-Kanal) und `channels.ticket-log` (Log) setzen.
2. **Module → Tickets**: Panel anlegen (Kennung, Kanal, Darstellung „Auswahl als“), Kategorien hinzufügen. Pro Kategorie mindestens **Ticket-Kategorie** (Discord-Kategorie, unter der die Kanäle entstehen) und **Team-Rollen** setzen, optional ein Formular.
3. Speichern – Änderungen wirken sofort.
4. **Verwalten → Tickets → Ticket-Panels → Neu posten**, um das Panel in seinen Kanal zu stellen.

![Ticketliste mit Status, Bewertung und Ticket-Panels](images/dashboard/tickets.webp)

*Beispieldaten: Ticketliste mit Status, Bewertung und Ticket-Panels*

### Per Befehl

1. `configs/modules/tickets.yml` bearbeiten (wird beim ersten Start mit einem Beispiel-Panel `support` angelegt).
2. `/tickets reload` – lädt die Datei neu und prüft sie.
3. `/tickets setup-panel panel-id:support` – postet das Panel.

> Beim Bot-Start postet Grumpy jedes aktive Panel automatisch, sofern noch keine Panel-Nachricht existiert oder die gespeicherte gelöscht wurde. Die Nachrichten-ID merkt sich der Bot in der Datenbank.

## Befehle

### Verwaltung – `/tickets`

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/tickets setup-panel panel-id` | Server verwalten | Postet das Panel in seinen Kanal (ohne eigenen Kanal: `channels.support`). |
| `/tickets list-panels` | Server verwalten | Listet alle Panels mit Status, Kanal, Anzahl Kategorien und Darstellung. |
| `/tickets show` | Server verwalten | Zeigt die aktuellen Einstellungen (Log-/Transkript-Kanal, Namensschema, Transkripte, Panels). |
| `/tickets set-channel feature:transcript channel` | Server verwalten | Setzt `transcriptChannelId` in `tickets.yml`. Der Log-Kanal kommt aus `config.yml`. |
| `/tickets history user` | Server verwalten | Ticket-Verlauf eines Mitglieds (offen/geschlossen, Kategorie, Zeitpunkte). |
| `/tickets force-close id [reason]` | Server verwalten | Schließt ein Ticket per Nummer von überall – mit Transkript. Ist der Kanal schon weg, wird es nur in der Datenbank geschlossen. |
| `/tickets reopen id` | Server verwalten | Öffnet ein geschlossenes Ticket in einem neuen Kanal (`ticket-<nr>-reopened`) wieder. |
| `/tickets stats [days]` | Server verwalten | Statistik: gesamt/offen/geschlossen, Ø Bewertung, Ø Zeit bis Claim und bis Schließen, nach Kategorie. Ohne `days` = gesamter Zeitraum. |
| `/tickets reload` | Server verwalten | Lädt `tickets.yml` neu und startet den Auto-Close-Lauf mit den neuen Werten. |

### Im Ticket – `/ticket`

Nur in einem offenen Ticket-Kanal nutzbar.

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/ticket close [reason]` | Ersteller oder Team-Rolle der Kategorie | Schließt das Ticket: Transkript, Log, Bewertung, Kanal wird nach kurzer Zeit gelöscht. |
| `/ticket claim` | Team-Rolle der Kategorie | Übernimmt das Ticket (nur wenn die Kategorie „Übernehmen möglich“ hat). |
| `/ticket unclaim` | wer das Ticket übernommen hat | Gibt das Ticket wieder frei. |
| `/ticket info` | alle im Ticket | Ersteller, Kategorie, Status, Übernahme, Öffnungszeit und Formular-Antworten. |
| `/ticket transfer category` | Team-Rolle der Kategorie | Verschiebt das Ticket in eine andere Kategorie **desselben Panels** (Kategorie-ID aus `tickets.yml`). |

Die Buttons im Ticket (**Übernehmen**, **Schließen** mit optionalem Grund) machen dasselbe wie die Befehle.

## Einstellungen

Datei: `configs/modules/tickets.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Tickets aktiv |
| `transcriptChannelId` | `"0"` | Transkript-Kanal. `0` = `channels.ticket-log` aus `config.yml` |
| `namingFormat` | `ticket-{user}-{id}` | Kanalname. `{user}` = bereinigter Benutzername, `{id}` = Ticketnummer (4-stellig aufgefüllt) |
| `transcripts.enabled` | `true` | Transkripte speichern |
| `transcripts.format` | `html` | Transkript-Format: `html`, `text` oder `both` |
| `autoClose.enabled` | `true` | Inaktive Tickets schließen (die Frist steht pro Kategorie) |
| `autoClose.checkIntervalMinutes` | `30` | Prüfintervall (Minuten), 5–1440 |
| `autoClose.warnBeforeMinutes` | `0` | Vorwarnung im Ticket (Minuten vorher), `0` = ohne Warnung |
| `rating.enabled` | `true` | Bewertung nach Schließen |
| `rating.dmOwner` | `true` | Per DM fragen. Aus = im Ticket-Kanal fragen (der Kanal bleibt dann 5 Minuten stehen) |
| `rating.promptTitle` | `How was your support experience?` | Titel der Frage |
| `rating.promptMessage` | (Text mit `{{id}}`, `{{guild}}`) | Text der Frage |
| `rating.thanksMessage` | `Thanks for your feedback! ⭐` | Dankeschön-Text |
| `panels[].id` | – | Kennung (ID) des Panels, z. B. `support` – für `/tickets setup-panel` |
| `panels[].enabled` | `true` | Panel aktiv |
| `panels[].channelId` | – | Panel-Kanal. `0` = `channels.support` |
| `panels[].embed` | Support-Embed | Embed: Titel, Beschreibung, Farbe, Bilder, Autor, Footer, Felder, Zeitstempel – siehe [Konfiguration](Configuration#embed-felder) |
| `panels[].layout` | `select-menu` | Auswahl als `select-menu` (Dropdown) oder `buttons` |
| `panels[].placeholder` | `Choose a category...` | Dropdown-Platzhalter |
| `panels[].categories[].id` | – | Kennung der Kategorie (für `/ticket transfer`) |
| `panels[].categories[].label` | – | Kategoriename |
| `panels[].categories[].emoji` | `""` | Emoji |
| `panels[].categories[].description` | `""` | Beschreibung im Dropdown |
| `panels[].categories[].parentChannelId` | – | Ticket-Kategorie: Discord-Kategorie, unter der die Ticket-Kanäle entstehen (Pflicht) |
| `panels[].categories[].staffRoleIds` | `[]` | **Team-Rollen**: sehen das Ticket, dürfen übernehmen, verschieben, schließen. Neu eingetragene Rollen prüft das Dashboard wie eine Rollenvergabe (unter deiner höchsten Rolle, keine Team-Rechte außer für Administratoren) |
| `panels[].categories[].pingRoleIds` | `[]` | **Rollen anpingen** beim Öffnen. Eine neu eingetragene, nicht erwähnbare Rolle (oder @everyone) darfst du nur setzen, wenn du „@everyone erwähnen“ hast |
| `panels[].categories[].maxOpenPerUser` | `1` | Offene Tickets pro Person, `0` = unbegrenzt |
| `panels[].categories[].claimable` | `true` | **Übernehmen möglich** – ein Teammitglied kann das Ticket übernehmen (Claim); dann sieht jeder, wer zuständig ist |
| `panels[].categories[].welcomeMessage` | Begrüßungstext | Begrüßung im Ticket, Platzhalter wie `%user_mention%` |
| `panels[].categories[].autoCloseAfterHours` | `0` | Schließen nach Inaktivität (Stunden), `0` = nie |
| `panels[].categories[].form.enabled` | `true` | Formular vor dem Öffnen |
| `panels[].categories[].form.title` | `Open Ticket` | Formular-Titel (max. 45 Zeichen) |
| `panels[].categories[].form.fields[].id` | – | Kennung des Felds |
| `panels[].categories[].form.fields[].label` | – | Beschriftung (max. 45 Zeichen) |
| `panels[].categories[].form.fields[].style` | `paragraph` | `short` (einzeilig) oder `paragraph` (mehrzeilig) |
| `panels[].categories[].form.fields[].required` | `true` | Pflichtfeld |
| `panels[].categories[].form.fields[].placeholder` | – | Platzhaltertext |
| `panels[].categories[].form.fields[].minLength` | – | Mindestlänge (Zeichen) |
| `panels[].categories[].form.fields[].maxLength` | – | Höchstlänge (Zeichen) |

Grenzen: max. 25 Kategorien pro Panel, max. 5 Formularfelder pro Kategorie.

> Beispiel: `ticket-{user}-{id}` → `ticket-sven-0042`. Beim Kanalnamen gibt es nur `{user}` und `{id}` – so steht es seit 2.2.0 auch im Hilfetext des Dashboards.

## Dashboard – Verwalten → Tickets

- **Liste** mit Filter (Alle/Offen/Geschlossen) und Suche nach Nummer, Name, ID oder Schließgrund.
- **Detail**: Ersteller, Kategorie, Status, „Übernommen von“, Schließgrund, Bewertung, Formular-Antworten und **Transkript anzeigen** (für Tickets, die seit Version 2.1.0 geschlossen wurden).
- **Aktionen** bei offenen Tickets: Übernehmen / Freigeben (nur mit Team-Rolle der Kategorie), Schließen (mit Transkript), Mitglied hinzufügen / entfernen.
- **Ticket-Panels → Neu posten**: stellt ein Panel erneut in seinen Kanal, z. B. nachdem es gelöscht wurde oder nach geänderten Einstellungen – wie `/tickets setup-panel`. Du brauchst den Bereich **Tickets** und „Server verwalten“; deaktivierte Panels lassen sich nicht posten. (In 2.1.0 lieferte dieser Knopf für alle einen Rechtefehler; seit 2.1.1 funktioniert er.)

Die Bereichsrechte für „Tickets“ legst du unter [Dashboard-Zugriff](Dashboard) fest.

## Beispiele

### Szenario: Zwei Kategorien mit getrennten Teams

```yaml
panels:
  - id: support
    channelId: "0"            # → channels.support
    layout: buttons
    embed:
      title: "🎫 Support"
      description: "Wähle dein Anliegen."
    categories:
      - id: technik
        label: Technik
        emoji: "🛠️"
        parentChannelId: "123456789012345678"
        staffRoleIds: ["234567890123456789"]
        maxOpenPerUser: 1
        autoCloseAfterHours: 72
        form:
          enabled: true
          title: Technische Frage
          fields:
            - id: problem
              label: Was genau klappt nicht?
              style: paragraph
              minLength: 10
      - id: bewerbung
        label: Bewerbung
        parentChannelId: "345678901234567890"
        staffRoleIds: ["456789012345678901"]
        claimable: false
        form:
          enabled: false
```

Danach `/tickets reload` und `/tickets setup-panel panel-id:support`.

### Szenario: Ticket landet in der falschen Kategorie

Ein Team-Mitglied tippt im Ticket `/ticket transfer category:bewerbung`. Grumpy verschiebt den Kanal unter die neue Discord-Kategorie und setzt die Rechte für die neuen Team-Rollen.

### Szenario: Ticket versehentlich geschlossen

`/tickets history user:@Name` zeigt die Nummer, `/tickets reopen id:42` legt einen neuen Kanal an, pingt den Ersteller und übernimmt die Formular-Antworten.

## Häufige Probleme

**Panel erscheint nicht** – `panels[].channelId` ist `0` und `channels.support` ist leer, oder der Kanal ist kein Textkanal. Im Log steht `panel "<id>" has no channelId`. Kanal setzen, dann `/tickets setup-panel`.

**„Kategorie hat keine parentChannelId“** – Jede Kategorie braucht eine Discord-Kategorie in `parentChannelId`, sonst kann kein Kanal erstellt werden.

**Team sieht das Ticket nicht / kann nicht übernehmen** – Für Tickets zählen **nur** die `staffRoleIds` der Kategorie. `roles.support` aus `config.yml` gilt nur für `/report`-Buttons, nicht für Tickets.

**Transkript fehlt** – `transcripts.enabled` aus, oder weder `transcriptChannelId` noch `channels.ticket-log` gesetzt bzw. erreichbar. Im Dashboard gibt es Transkripte nur für Tickets, die nach dem Update auf 2.1.0 geschlossen wurden.

**„Du hast bereits ein offenes Ticket“** – `maxOpenPerUser` ist erreicht. `0` erlaubt beliebig viele.

**YAML-Fehler nach Bearbeitung** – `/tickets reload` zeigt die Zod-Fehlermeldung mit Pfad. Häufig: mehr als 25 Kategorien, mehr als 5 Formularfelder, Feld-Label länger als 45 Zeichen.

## Siehe auch

- [Hilfe](GrumpyHelp) – Quick-Action „Ticket öffnen“
- [Moderation](GrumpyMod) – `/report` und Support-Rollen
- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Konfiguration](Configuration)
