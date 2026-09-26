# Eigene Befehle (`customcmd`)

> 🇬🇧 [English version](GrumpyCommands-EN)

Selbst definierte Server-Befehle ohne Programmieren: eine Textantwort, ein Embed oder ein Rollen-Schalter. Admins legen sie mit `/cc` oder im Dashboard an, Mitglieder rufen sie mit `/cmd <name>` auf.

| | |
|---|---|
| Addon-Schalter | `addons.customcmd` in `config.yml` |
| Einstellungen | keine YAML – alles in der Datenbank (pro Server) |
| Dashboard | ja – Inhalte & Automationen → Befehle & Trigger → Tab „Eigene Befehle“ |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

- Häufige Fragen („Wie lautet die Server-IP?“) mit einem Befehl beantworten.
- Regeln oder Infos als hübsches Embed abrufbar machen.
- Mitglieder sich selbst eine harmlose Rolle an- und abschalten lassen (z. B. Benachrichtigungs-Rolle).

Alle eigenen Befehle laufen über **einen** Slash-Befehl `/cmd` mit Autovervollständigung – Discord muss dafür nichts neu registrieren, neue Befehle sind sofort nutzbar.

## Einrichten

### Im Dashboard

**Inhalte & Automationen → Befehle & Trigger → Eigene Befehle → Neuer Befehl**: Name, Art (Text / Embed (JSON) / Rolle an/aus), Antwort bzw. „Rolle, die umgeschaltet wird“, Beschreibung und optional „Nur für diese Rollen (leer = alle)“. Die Art lässt sich nach dem Anlegen nicht mehr ändern. Das Dashboard zeigt zu jedem Befehl, wie oft er benutzt wurde.

![Eigene Befehle mit Text-, Embed- und Rollen-Befehl](images/dashboard/befehle-trigger.webp)

*Beispieldaten: Eigene Befehle mit Text-, Embed- und Rollen-Befehl*

### Per Befehl

```
/cc add name:ip type:text response:Unsere Server-IP: play.example.net description:Server-Adresse
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/cmd name` | Alle (bzw. nur die erlaubte Rolle) | Führt einen eigenen Befehl aus. Die Autovervollständigung zeigt nur Befehle, die du benutzen darfst. |
| `/cc add name type response [description] [allowed-role]` | Server verwalten | Legt einen Befehl an. `type`: `text`, `embed` (JSON) oder `role-toggle` (dafür zusätzlich „Rollen verwalten“). |
| `/cc edit name [response] [description] [allowed-role] [clear-permissions]` | Server verwalten | Ändert Antwort, Beschreibung oder Rollen-Beschränkung. `clear-permissions:true` hebt die Beschränkung auf (nicht zusammen mit `allowed-role`). |
| `/cc delete name` | Server verwalten | Löscht den Befehl. |
| `/cc list` | Alle | Liste der Befehle. Rollen-beschränkte sieht nur, wer sie nutzen darf (Admins sehen alle). |
| `/cc info name` | Alle (mit gleicher Sichtbarkeitsregel) | Typ, Nutzungen, Ersteller, Beschreibung. |

### Befehlsarten

| Art | `response` enthält | Verhalten |
|---|---|---|
| `text` | Text (max. 2000 Zeichen) | Antwortet mit dem Text. Platzhalter wie `%user_mention%`, `%guild_name%` werden ersetzt; Erwähnungen pingen niemanden. |
| `embed` | JSON mit `title` und/oder `description`, optional `color` (Hex) | Antwortet mit einem Embed. Das Format passt zum JSON-Export des [Embed-Builders](GrumpyEmbed). |
| `role-toggle` | Rollen-ID | Gibt dem Aufrufer die Rolle bzw. nimmt sie wieder weg (private Antwort). |

**Namen:** 1–32 Zeichen, nur `a–z`, `0–9`, `_` und `-` (wird kleingeschrieben).

## Einstellungen

Keine YAML. Pro Befehl speichert Grumpy in der Datenbank: Name, Art, Antwort, Beschreibung, erlaubte Rollen, Ersteller und Nutzungszähler.

### Sicherheitsregeln für `role-toggle`

Einen `role-toggle`-Befehl anlegen darf nur, wer selbst **„Rollen verwalten“** hat (oder der Serverinhaber) – denn danach kann **jeder**, der den Befehl benutzt, sich die Rolle selbst geben. Sonst: „Einen `role-toggle`-Befehl darf nur anlegen, wer „Rollen verwalten“ hat.“

Grumpy lehnt eine Rolle ab, wenn sie …

- von einer Integration verwaltet wird (Bot-/Booster-Rolle),
- gleich hoch oder höher als Grumpys höchste Rolle ist,
- gefährliche Rechte hat: Administrator, Server verwalten, Rollen verwalten, Kanäle verwalten, Webhooks verwalten, Mitglieder bannen/kicken/moderieren, Nachrichten verwalten oder @everyone erwähnen,
- Dashboard-Zugriff gibt (Rolle aus den Dashboard-Rollenregeln),
- gleich hoch oder höher als deine eigene höchste Rolle ist (außer du bist Serverinhaber).

Die Prüfung läuft beim Anlegen **und** bei jeder Ausführung.

## Beispiele

### Szenario: Regel-Embed

```
/cc add name:regeln type:embed response:{"title":"📜 Serverregeln","description":"1. Respekt\n2. Kein Spam","color":"#5865F2"}
```

Tipp: Mit `/embed build` gestalten, **JSON exportieren** und das Ergebnis hier einfügen.

### Szenario: Benachrichtigungs-Rolle zum Selbst-Abonnieren

```
/cc add name:news-ping type:role-toggle response:123456789012345678 description:News-Ping an/aus
```

Mitglieder tippen `/cmd name:news-ping` – einmal an, nochmal aus.

### Szenario: Befehl nur fürs Team

```
/cc add name:mod-hilfe type:text response:Leitfaden: … allowed-role:@Team
```

## Häufige Probleme

**„Befehl existiert bereits“** – Namen sind pro Server eindeutig. Mit `/cc edit` ändern.

**Embed-JSON wird abgelehnt** – Es muss ein JSON-Objekt sein, mit `title` oder `description` als Text.

**Rollen-Schalter meldet „Rolle zu hoch“ / „gefährlich“** – Siehe Sicherheitsregeln oben. Grumpys Rolle in den Servereinstellungen über die Zielrolle ziehen.

**Befehl erscheint nicht in der Autovervollständigung** – Er ist auf eine Rolle beschränkt, die du nicht hast.

## Siehe auch

- [Trigger](GrumpyTriggers) – automatische Antworten ohne Befehl
- [Embed-Builder](GrumpyEmbed)
- [Selbst wählbare Rollen](GrumpyReactionRoles) – Rollen per Button/Menü
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
