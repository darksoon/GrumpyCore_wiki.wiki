# Dashboard: Inhalte & Automationen

> 🇬🇧 [English version](Dashboard-Content-EN)

Die Menügruppe **Inhalte & Automationen** bündelt alles, was Grumpy postet oder automatisch erledigt. Diese Seiten gibt es auf **jedem** Server, die Daten sind je Server getrennt.

| Menüpunkt | Bereich (Dashboard-Zugriff) | Module |
|---|---|---|
| Inhalte erstellen | Inhalte erstellen | [Embed-Builder](GrumpyEmbed), [Ankündigungen](GrumpyAnnouncements), [Events](GrumpyEvents), [Umfragen](GrumpyPolls) |
| Selbst wählbare Rollen | Reaktionsrollen | [Selbst wählbare Rollen](GrumpyReactionRoles) |
| Befehle & Trigger | Befehle und Trigger | [Eigene Befehle](GrumpyCommands), [Trigger](GrumpyTriggers) |
| Feeds | Feeds | [RSS](GrumpyRss), [YouTube](GrumpyYoutube), [Twitch](GrumpyTwitch) |
| Server-Zähler | Zähler | [Server-Statistik](GrumpyServerstats) |

## Allgemeine Regeln

- **Gleiche Regeln wie der Befehl.** Grumpy prüft deine echten Discord-Rechte, genau wie beim Slash-Befehl.
- **Zielkanal:** Nur Text- oder Ankündigungskanäle. Grumpy muss dort „Kanal ansehen“, „Nachrichten senden“ und (für Embeds) „Links einbetten“ haben – **und du selbst** musst dort schreiben dürfen. Sonst erscheint z. B. „Du darfst in diesem Kanal selbst nicht schreiben.“
- **Ping-Rollen:** Eine nicht erwähnbare Rolle oder @everyone darfst du nur als Ping-Rolle setzen, wenn du „@everyone erwähnen“ hast. Das gilt auch beim **Bearbeiten**: Änderst du an einer Ankündigung oder einem Feed nur Kanal oder Text, prüft Grumpy die bereits eingetragene Ping-Rolle gegen deine Rechte.
- **Ausgeschaltete Module:** Einträge lassen sich ansehen und bearbeiten, wirken aber erst, wenn das Modul unter „Module“ wieder an ist. Neue Feeds, Ankündigungen, Events, Umfragen, Zähler und Verlosungen lassen sich bei ausgeschaltetem Modul nicht anlegen.
- Jede Änderung landet im [Audit-Log](Dashboard-Audit-Log).

## Inhalte erstellen

„Embeds senden, Ankündigungen planen, Events und Umfragen starten.“ Die Seite hat vier Reiter.

### Embed senden

Baue ein Embed mit **Titel**, **Beschreibung**, **Farbe**, **Titel-Link**, **Bild-URL**, **Vorschaubild-URL**, **Fußzeile**, **Autor**, **Felder** (Name, Wert, „nebeneinander“) und **Zeitstempel anzeigen**. Rechts siehst du eine Vorschau. **Senden** postet es in den gewählten Kanal. Es gelten dieselben Prüfungen wie bei `/embed` ([Embed-Builder](GrumpyEmbed)).

![„Inhalte erstellen“ → Embed senden, mit Vorschau](images/dashboard/erstellen-embed.webp)

*Beispieldaten: „Inhalte erstellen“ → Embed senden, mit Vorschau*

### Ankündigungen

**Neue Ankündigung**: Kanal, Text (bis 1800 Zeichen), optionale Ping-Rolle, Zeitpunkt und **Wiederholung** (einmalig, täglich, wöchentlich, monatlich). Geplante Ankündigungen kannst du bearbeiten oder **Abbrechen**. Siehe [Ankündigungen](GrumpyAnnouncements).

### Events

**Neues Event**: Kanal, Titel, Beschreibung, **Beginn**, **Max. Teilnehmer (0 = unbegrenzt)**. Die Liste zeigt die Zusagen. **Absagen** löscht die Event-Nachricht. Siehe [Events](GrumpyEvents).

### Umfragen

**Neue Umfrage**: Kanal, Frage, 2–10 Antworten, Dauer in Stunden (0 = Maximum aus den Umfrage-Einstellungen bzw. unbegrenzt). Laufende Umfragen kannst du **Beenden**. Umfragen erstellen und beenden braucht „Nachrichten verwalten“. Siehe [Umfragen](GrumpyPolls).

> Verlosungen startest du unter **Verwalten → Verlosungen**, siehe [Mitglieder & Moderation](Dashboard-Members#verlosungen).

## Selbst wählbare Rollen

„Mitglieder wählen ihre Rollen über Schaltflächen oder Auswahlmenüs selbst.“

![Selbst wählbare Rollen: Panel mit Button- und Auswahlmenü-Gruppe](images/dashboard/reaction-roles.webp)

*Beispieldaten: Selbst wählbare Rollen: Panel mit Button- und Auswahlmenü-Gruppe*

1. **Neues Panel**: Kanal, Titel, Beschreibung, Farbe.
2. **Gruppe hinzufügen**: Darstellung **Buttons** oder **Auswahlmenü**, Überschrift, **Max. Auswahl (0 = unbegrenzt)**, **Pflicht-Rolle** (nur wer sie hat, darf wählen), Platzhalter im Menü.
3. **Rolle hinzufügen**: Rolle, Beschriftung, Emoji, Beschreibung (nur Auswahlmenü), Button-Farbe (Blau, Grau, Grün, Rot).
4. Reihenfolge mit **Nach oben/Nach unten** anpassen.
5. **Posten** schickt das Panel in den Kanal. Nach späteren Änderungen **Aktualisieren**. Hast du den Kanal geändert, zeigt das Panel „Kanal geändert – Panel bitte neu posten.“

Bearbeiten braucht „Rollen verwalten“. Ohne dieses Recht kannst du die Panels nur ansehen. Rollen mit gefährlichen Rechten oder Rollen über deiner höchsten Rolle werden abgelehnt. Siehe [Selbst wählbare Rollen](GrumpyReactionRoles).

## Befehle & Trigger

„Eigene /cmd-Befehle und automatische Antworten auf Stichwörter.“

![Eigene Befehle mit Text-, Embed- und Rollen-Befehl](images/dashboard/befehle-trigger.webp)

*Beispieldaten: Eigene Befehle mit Text-, Embed- und Rollen-Befehl*

### Reiter „Eigene Befehle“

**Neuer Befehl** mit:

| Feld | Bedeutung |
|---|---|
| Name (a–z, 0–9, _ -) | wird als `/cmd <name>` aufgerufen, max. 32 Zeichen |
| Art | **Text**, **Embed (JSON)** oder **Rolle an/aus** – lässt sich nach dem Anlegen nicht mehr ändern |
| Antwort | Text, Embed-JSON bzw. die Rolle, die umgeschaltet wird |
| Beschreibung | kurze Erklärung (max. 100 Zeichen) |
| Nur für diese Rollen (leer = alle) | wer den Befehl benutzen darf |

**Rolle an/aus** darf nur anlegen, wer „Rollen verwalten“ hat. Die Rolle darf keine gefährlichen Rechte haben, keinen Dashboard-Zugriff geben und muss unter Grumpys und deiner höchsten Rolle liegen. Die Liste zeigt, wie oft ein Befehl benutzt wurde. Siehe [Eigene Befehle](GrumpyCommands).

### Reiter „Text-Trigger“

**Neuer Trigger**: Stichwort, **Auslösen bei** „genau diesem Text“ oder „Text enthält Stichwort“, **Antwort-Art** Text oder Embed (JSON: title, description, color), Antwort. Maximal 50 Trigger pro Server („x von 50 Triggern“). Siehe [Trigger](GrumpyTriggers).

## Feeds

„Neue Beiträge, Videos und Livestreams automatisch posten.“

![Feeds für RSS, YouTube und Twitch](images/dashboard/feeds.webp)

*Beispieldaten: Feeds für RSS, YouTube und Twitch*

| Art | Eingabe |
|---|---|
| RSS / Atom | Feed-URL, Kanal, Ping-Rolle |
| YouTube | YouTube-Kanal-ID (UC…) oder Kanal-Link, Anzeigename, Kanal, Ping-Rolle |
| Twitch | Twitch-Name oder Link, Kanal, Ping-Rolle |

Bestehende Feeds kannst du bearbeiten (Kanal, Ping-Rolle, Anzeigename) oder löschen. Die Liste zeigt Fehlschläge, ob ein Feed **pausiert** ist und bei Twitch, ob der Kanal gerade **LIVE** ist.

Für Twitch müssen `twitchClientId` und `twitchClientSecret` in der [Konfiguration](Configuration) stehen. Fehlen sie, wird der Eintrag trotzdem gespeichert, mit dem Hinweis, dass die Live-Erkennung erst danach startet.

„Feed jetzt prüfen“ gibt es nur als Befehl. Details: [RSS](GrumpyRss), [YouTube](GrumpyYoutube), [Twitch](GrumpyTwitch).

## Server-Zähler

„Kanalnamen als Live-Zähler (z. B. Mitglieder oder Minecraft-Spieler). Aktualisierung alle 10 Minuten.“

![Server-Zähler für Mitglieder und Minecraft-Spieler](images/dashboard/zaehler.webp)

*Beispieldaten: Server-Zähler für Mitglieder und Minecraft-Spieler*

**Zähler anhängen**: einen Sprach- oder Textkanal wählen, dann **Was wird gezählt?** und die **Vorlage** (`{count}` wird ersetzt, max. 90 Zeichen).

| Typ | Standard-Vorlage |
|---|---|
| Mitglieder gesamt | `👥 Members: {count}` |
| Menschen (ohne Bots) | `🙋 Humans: {count}` |
| Bots | `🤖 Bots: {count}` |
| Server-Boosts | `💎 Boosts: {count}` |
| Minecraft-Spieler (alle Server) | `🎮 Minecraft: {count} online` |

Grumpy braucht im Kanal „Kanäle verwalten“, sonst erscheint „Grumpy braucht in diesem Kanal „Kanäle verwalten“.“ Weil Zähler Kanäle umbenennen, brauchst **du** zum Anhängen, Ändern und Entfernen ebenfalls „Kanäle verwalten“ (beim Anhängen im gewählten Kanal); sonst: „Zähler benennen Kanäle um — dafür brauchst du „Kanäle verwalten“.“ Neue Zähler zeigen „Erste Umbenennung folgt mit dem nächsten Durchlauf.“ Siehe [Server-Statistik](GrumpyServerstats).

## Siehe auch

- [Mitglieder & Moderation](Dashboard-Members)
- [Dashboard – Einstieg & Zugriff](Dashboard)
