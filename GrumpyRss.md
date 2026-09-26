# RSS (`rss`)

> 🇬🇧 [English version](GrumpyRss-EN)

Grumpy liest RSS- und Atom-Feeds und postet neue Einträge automatisch als Embed in einen Kanal – optional mit Rollen-Ping.

| | |
|---|---|
| Addon-Schalter | `addons.rss` in `config.yml` |
| Einstellungen | keine YAML, alles in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Feeds → „RSS / Atom“ (Bereich „Feeds“) |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

Blog-Artikel, Patchnotes, Forenbeiträge, Status-Seiten – alles, was einen RSS- oder Atom-Feed hat, landet automatisch in Discord.

So arbeitet der Feed-Abruf:
- Alle **10 Minuten** werden alle Feeds abgefragt.
- Beim **ersten** Abruf merkt sich Grumpy nur den aktuellen Stand und postet **nichts** – sonst würde ein alter Blog seine komplette Historie in den Kanal kippen. Erst danach neu erscheinende Einträge werden gepostet.
- Pro Durchlauf höchstens **5 neue Einträge** je Feed, älteste zuerst.
- Das Embed enthält Titel, Link und bis zu 300 Zeichen Beschreibung.
- Schlägt ein Feed **10-mal hintereinander** fehl (nicht erreichbar, kein gültiges XML), pausiert Grumpy ihn für **24 Stunden** und versucht es danach automatisch wieder. Im Dashboard steht dann „pausiert“ bzw. die Zahl der Fehlschläge.
- Nur öffentliche `http(s)`-Adressen: interne oder private Adressen werden abgelehnt, auch über Weiterleitungen (siehe [Schutzfunktionen](Security)).

## Einrichten

### Im Dashboard

1. **Inhalte & Automationen → Feeds**, Abschnitt **RSS / Atom**.
2. Feed-URL eintragen, Kanal wählen, optional Ping-Rolle, hinzufügen.
3. Bestehende Feeds kannst du dort umhängen (Kanal, Ping-Rolle) oder entfernen.

![Feeds für RSS, YouTube und Twitch](images/dashboard/feeds.webp)

*Beispieldaten: Feeds für RSS, YouTube und Twitch*

Das Dashboard prüft dabei, dass Grumpy im Kanal schreiben und Links einbetten darf, dass **du** dort schreiben darfst und dass du die Ping-Rolle selbst erwähnen dürftest (nicht erwähnbare Rollen nur mit „@everyone, @here und alle Rollen erwähnen“). Beim Bearbeiten gilt das auch für die bereits eingetragene Ping-Rolle, wenn du sie nicht änderst.

### Per Befehl

```
/rss add url:https://example.org/feed.xml channel:#news ping-role:@Blog
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/rss add` | Server verwalten | Abonniert einen Feed. Optionen: `url` (RSS/Atom, Pflicht), `channel` (Text- oder Ankündigungskanal, Standard: aktueller Kanal), `ping-role` (optional). Antwort enthält die Feed-ID. |
| `/rss remove` | Server verwalten | Entfernt das Abo mit der angegebenen `id` (siehe `/rss list`). |
| `/rss list` | Server verwalten | Listet alle Feeds des Servers mit ID, Kanal, URL und Ping-Rolle. |

## Einstellungen

Keine YAML-Datei. Pro Feed speichert Grumpy:

| Feld | Bedeutung |
|---|---|
| Feed-URL | absolute `http(s)`-Adresse des Feeds |
| Kanal | wohin neue Einträge gepostet werden |
| Ping-Rolle | optional, wird bei jedem neuen Eintrag erwähnt |
| Gesehene Einträge | intern: welche Einträge schon gepostet/als gesehen markiert sind |
| Fehlschläge / pausiert seit | intern: Fehlerzähler und Pause-Zeitpunkt |

Grenzen: höchstens **20 Feeds pro Server**.

## Beispiele

### Szenario: Patchnotes eines Spiels

1. Feed-Adresse der Patchnotes-Seite heraussuchen (oft `/feed`, `/rss` oder `.xml`).
2. `/rss add url:<Feed-URL> channel:#patchnotes`
3. Nach dem ersten Abruf (bis zu 10 Minuten) ist der Feed „scharf“. Der nächste neue Artikel erscheint automatisch.

## Häufige Probleme

**„Ungültige URL“** – Nur vollständige `http://`- oder `https://`-Adressen.

**„Diese URL zeigt auf eine interne/private Adresse …“** – Das ist aus Sicherheitsgründen gesperrt. Nimm die öffentliche Adresse des Feeds.

**Nach dem Hinzufügen kommt nichts** – Normal: Der erste Abruf legt nur die Grundlinie fest. Erst neue Einträge werden gepostet.

**Feed „pausiert“** – 10 Fehlschläge am Stück. Prüfe die URL im Browser; nach 24 Stunden probiert Grumpy es automatisch erneut. Ein erfolgreicher Abruf setzt den Zähler zurück.

**Limit erreicht** – 20 Feeds pro Server. Entferne alte mit `/rss remove`.

## Siehe auch

- [YouTube](GrumpyYoutube) · [Twitch](GrumpyTwitch)
- [Inhalte & Automationen im Dashboard](Dashboard-Content)
- [Schutzfunktionen](Security)
