# Hilfe (`help`)

> 🇬🇧 [English version](GrumpyHelp-EN)

Ein automatisch gepflegter **Help-Hub**: ein Embed im Hilfe-Kanal mit Modul-Dropdown und Schnellzugriff-Buttons. Jedes Mitglied bekommt die Befehle des gewählten Moduls als private Antwort – kein Spam im Kanal.

| | |
|---|---|
| Addon-Schalter | `addons.help` in `config.yml` |
| Einstellungen | `configs/modules/help.yml` (im Dashboard: Module → Hilfe) |
| Dashboard | ja – nur die Einstellungen (Module → Hilfe) |
| Kanäle/Rollen aus config.yml | `channels.help` (Hub-Kanal), `channels.support` und `channels.verify` (Ziele der Quick-Actions) |

## Wofür

- Neue Mitglieder finden alle Funktionen an einer Stelle.
- Das Dropdown zeigt nur **aktive** Module (abgeschaltete Addons sind ausgeblendet).
- Team-Befehle erscheinen in der Modul-Hilfe nur für Mitglieder mit Moderationsrechten (Mitglieder moderieren, kicken, bannen, Nachrichten verwalten oder Server verwalten).
- Bis zu fünf **Quick-Actions** unter dem Dropdown: Sprung in einen Kanal oder eingebaute Aktionen „Ticket öffnen“ / „Verifizieren“.

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen**: Kanal **Hilfe** (`channels.help`) setzen.
2. **Module → Hilfe**: Embed-Text, Quick-Actions und eigene Modul-Beschreibungen anpassen, speichern.
3. Der Hub erscheint beim nächsten Bot-Start automatisch – oder sofort mit `/help redeploy`.

### Per Befehl

1. `/settings channel key:help channel:#hilfe`
2. `/help redeploy` – postet den Hub.
3. Nach Änderungen an `help.yml`: `/help reload` – aktualisiert den bestehenden Hub **an Ort und Stelle** (postet keinen neuen).

> Beim Start prüft Grumpy den gespeicherten Hub: Existiert die Nachricht noch, wird sie bearbeitet; fehlt sie, wird sie neu gepostet.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/help show` | Alle | Zeigt den Help-Hub privat (nur für dich sichtbar). |
| `/help module name` | Alle | Befehlsliste eines Moduls (Autovervollständigung, nur aktive Module). Team-Befehle nur mit Moderationsrechten. |
| `/help redeploy` | Server verwalten | Postet den Hub neu in `channels.help`. Die alte Nachricht wird erst gelöscht, wenn die neue steht. |
| `/help reload` | Server verwalten | Lädt `help.yml` neu und aktualisiert den bestehenden Hub. |

## Einstellungen

Datei: `configs/modules/help.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Help-Hub aktiv |
| `embed` | „📚 Befehlsübersicht“ | Embed: Titel, Beschreibung, Farbe, Bilder, Autor, Footer, Felder, Zeitstempel – siehe [Konfiguration](Configuration#embed-felder) |
| `quickActions[].label` | – | Beschriftung des Buttons (max. 80 Zeichen) |
| `quickActions[].emoji` | `""` | Emoji |
| `quickActions[].style` | `Secondary` | Stil: `Primary` (blau), `Secondary` (grau), `Success` (grün), `Danger` (rot) |
| `quickActions[].jumpToChannelId` | – | Springt zu Kanal (Kanal-ID) |
| `quickActions[].action` | – | Aktion: `ticket` (verweist auf `channels.support`) oder `verify` (verweist auf `channels.verify`) |
| `moduleDescriptions` | `{}` | Eigene Modul-Beschreibungen: Modul-Key → Text. Leer = Standardtext |

Standard-Quick-Actions: „Ticket öffnen“ (🎫, `ticket`) und „Verifizieren“ (✅, `verify`). Pro Quick-Action entweder `jumpToChannelId` **oder** `action`. Maximal 5 Buttons.

## Beispiele

### Szenario: Regeln-Button ergänzen

```yaml
quickActions:
  - label: Ticket öffnen
    emoji: "🎫"
    style: Primary
    action: ticket
  - label: Regeln
    emoji: "📜"
    style: Secondary
    jumpToChannelId: "123456789012345678"
moduleDescriptions:
  leveling: "Sammle XP im Chat und im Voice – /rank zeigt deinen Stand."
```

Danach `/help reload`.

## Häufige Probleme

**Hub erscheint nicht** – `channels.help` ist leer oder kein Textkanal (Log: `channels.help not set`). Kanal setzen, dann `/help redeploy`.

**Änderungen an `help.yml` sind nicht zu sehen** – `/help reload` bearbeitet nur einen bereits geposteten Hub. Gibt es noch keinen, zuerst `/help redeploy`.

**Quick-Action „Ticket öffnen“ meldet fehlenden Kanal** – `channels.support` ist nicht gesetzt. Für „Verifizieren“ entsprechend `channels.verify`.

**Modul fehlt im Dropdown** – Das Addon ist in `config.yml` abgeschaltet.

## Siehe auch

- [Befehlsübersicht](Command-Reference)
- [Tickets](GrumpyTickets) · [Willkommen & Verifizierung](GrumpyWelcome)
- [Einstellungen (`/settings`)](GrumpySettings)
