# Vorschläge (`suggestions`)

> 🇬🇧 [English version](GrumpySuggestions-EN)

Mitglieder reichen Vorschläge per Slash-Befehl ein, die Community stimmt mit Reaktionen ab, das Team setzt einen Status. Der Autor wird bei jeder Statusänderung per DM informiert.

| | |
|---|---|
| Addon-Schalter | `addons.suggestions` in `config.yml` |
| Einstellungen | `configs/modules/suggestions.yml` (im Dashboard: Module → Vorschläge) |
| Dashboard | ja – Mitglieder & Moderation → Vorschläge (sichten, Status setzen) |
| Kanäle/Rollen aus config.yml | `channels.suggestions` (Fallback, wenn `channelId` leer ist) |

## Wofür

- Ein fester Kanal als „Vorschlagsbrett“: Jeder Vorschlag wird als Embed mit fortlaufender Nummer (`#12`) gepostet.
- Unter jedem Vorschlag setzt Grumpy automatisch 👍 und 👎 (einstellbar) als Abstimmung.
- Auf Wunsch entsteht zu jedem Vorschlag ein eigener Diskussions-Thread.
- Das Team vergibt einen von fünf Status: **Offen** (`pending`), **Angenommen** (`approved`), **Abgelehnt** (`denied`), **In Arbeit** (`in-progress`), **Umgesetzt** (`implemented`). Das Embed wird aktualisiert, optional mit Notiz.

## Einrichten

### Im Dashboard

1. Wähle den Hauptserver und öffne **Module → Vorschläge**.
2. Trage bei **Kanal** den Vorschlagskanal ein (oder lass das Feld leer und setze unter **Kanäle & Rollen** den Kanal `suggestions`).
3. Lege bei **Team-Rollen** fest, wer außer „Server verwalten“ den Status ändern darf.
4. Speichern – die Änderung wirkt sofort.

![Vorschläge mit Status und Notizen](images/dashboard/vorschlaege.webp)

*Beispieldaten: Vorschläge mit Status und Notizen*

Eingereichte Vorschläge verwaltest du unter **Mitglieder & Moderation → Vorschläge**: nach Status filtern, Status ändern, Notiz mitgeben. Der Autor wird genauso benachrichtigt wie beim Befehl.

### Per Befehl

1. Kanal-ID in `configs/modules/suggestions.yml` → `channelId` eintragen oder zentral mit `/settings channel` den Kanal `suggestions` setzen.
2. Bot neu starten oder warten, bis die YAML neu geladen wird (Dashboard-Speichern lädt sofort).
3. Testen mit `/suggestion submit`.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/suggestion submit text` | Alle | Reicht einen Vorschlag ein. Länge zwischen `minLength` und `maxLength`, danach gilt der Cooldown. Antwort nur für dich sichtbar mit der Nummer. |
| `/suggestion status id status [note]` | „Server verwalten“ oder eine der `staffRoles` | Setzt den Status (Offen, Angenommen, Abgelehnt, In Arbeit, Umgesetzt), aktualisiert das Embed und schickt dem Autor eine DM (wenn `dmOnStatusChange` an ist). Notiz max. 300 Zeichen. |
| `/suggestion list [status]` | Alle | Zeigt die letzten 15 Vorschläge, optional nach Status gefiltert (nur für dich sichtbar). |
| `/suggestion top [limit]` | Alle | Rangliste nach Stimmen (👍 minus 👎), live aus den Reaktionen gelesen. Betrachtet werden die 50 neuesten Vorschläge; `limit` 1–25, Standard 10. |

## Einstellungen

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | **Vorschläge aktiv** – aus = alle Befehle antworten mit „deaktiviert“. |
| `channelId` | `""` | **Kanal** für neue Vorschläge. Leer = `channels.suggestions` aus `config.yml`. |
| `cooldownMinutes` | `60` | **Wartezeit (Minuten)** zwischen zwei Vorschlägen desselben Mitglieds (0–1440, 0 = aus). |
| `minLength` | `10` | **Mindestlänge (Zeichen)** eines Vorschlags. |
| `maxLength` | `500` | **Höchstlänge (Zeichen)**. Wird zusätzlich als Eingabegrenze im Slash-Befehl registriert (max. 4000) – diese Grenze ändert sich erst nach einem Neustart. |
| `voteUpEmoji` | `👍` | **Emoji für Zustimmung**. |
| `voteDownEmoji` | `👎` | **Emoji für Ablehnung**. |
| `dmOnStatusChange` | `true` | **Autor bei Statuswechsel per DM informieren**. |
| `staffRoles` | `[]` | **Team-Rollen**, die den Status ändern dürfen. Leer = nur „Server verwalten“. |
| `threadEnabled` | `true` | **Diskussions-Thread anlegen** zu jedem neuen Vorschlag. Schlägt das fehl, wird der Vorschlag trotzdem gepostet. |
| `threadAutoArchiveMinutes` | `1440` | **Thread archivieren nach (Minuten)** – erlaubt: `60`, `1440`, `4320`, `10080`. |

Gespeichert wird pro Vorschlag in der Datenbank: Nummer, Autor, Text, Status, Kanal, Nachricht und Notiz.

## Beispiele

### Szenario: Vorschlagsbrett mit Team-Rolle

Du willst, dass die Rolle „Community-Team“ Vorschläge bearbeiten kann, ohne „Server verwalten“ zu haben.

1. Dashboard → **Module → Vorschläge** → **Team-Rollen**: „Community-Team“ hinzufügen.
2. Ein Mitglied schreibt `/suggestion submit text:Ein Minecraft-Eventkanal wäre cool`.
3. Grumpy postet `#7` im Vorschlagskanal, setzt 👍/👎 und öffnet einen Thread.
4. Das Team schreibt `/suggestion status id:7 status:In Arbeit note:Kommt nächste Woche` – das Embed zeigt den neuen Status, der Autor bekommt eine DM.

### Szenario: Spam bremsen

Setze `cooldownMinutes` auf `720` und `minLength` auf `30`. So kommen höchstens zwei Vorschläge pro Tag und Mitglied, und Ein-Wort-Vorschläge werden abgelehnt.

## Häufige Probleme

**„Kein Vorschlagskanal eingerichtet“** – Weder `channelId` noch `channels.suggestions` ist gesetzt. Einen der beiden Werte eintragen.

**Kein Thread erscheint** – Grumpy braucht im Vorschlagskanal das Recht „Öffentliche Threads erstellen“. Fehlt es, wird der Vorschlag ohne Thread gepostet.

**Mitglied bekommt keine DM** – Das Mitglied hat DMs von Servermitgliedern deaktiviert. Der Status wird trotzdem gesetzt.

**`/suggestion top` zeigt alte Vorschläge nicht** – Ausgewertet werden nur die 50 neuesten Vorschläge, weil die Stimmen live aus Discord gelesen werden.

**Team-Mitglied darf keinen Status setzen** – Die Rolle fehlt in `staffRoles`, oder das Mitglied hat nicht „Server verwalten“.

## Siehe auch

- [Umfragen](GrumpyPolls) – für schnelle Abstimmungen mit festen Antworten
- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Konfiguration](Configuration)
