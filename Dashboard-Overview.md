# Dashboard: Übersicht & Trends

> 🇬🇧 [English version](Dashboard-Overview-EN)

Die **Übersicht** ist die Startseite eines Servers im [Dashboard](Dashboard) (Menüpunkt **Dashboard**). Sie zeigt: „Was auf *Servername* los ist: Mitglieder, offene Tickets, Moderation der letzten 7 Tage und die neuesten Ereignisse.“

Benötigter Bereich: **Übersicht und Statistik** (Lesen genügt). Hast du darauf keinen Zugriff, landest du direkt auf dem ersten Bereich, den du sehen darfst.

## Direkt erledigen

Schnellzugriffe, die nur erscheinen, wenn du den jeweiligen Bereich öffnen darfst:

| Kachel | Führt zu |
|---|---|
| Tickets ansehen | [Tickets](Dashboard-Members#tickets) |
| Inhalt erstellen | [Inhalte erstellen](Dashboard-Content#inhalte-erstellen) |
| Module einstellen | [Module](Dashboard-Settings) (nur Hauptserver) |
| Minecraft prüfen | [Minecraft](Dashboard-Minecraft) (auf weiteren Servern statt „Module einstellen“) |

![Dashboard-Übersicht mit Schnellzugriffen, Kennzahlen, Entwicklung und letzter Aktivität](images/dashboard/uebersicht.webp)

*Beispieldaten: Dashboard-Übersicht mit Schnellzugriffen, Kennzahlen, Entwicklung und letzter Aktivität*

## Kennzahlen

| Kachel | Was sie zeigt |
|---|---|
| Mitglieder | Aktuelle Mitgliederzahl, darunter „+N diese Woche“ (Beitritte der letzten 7 Tage – nur, wenn der Bot fast alle Mitglieder im Cache hat) |
| Offene Tickets | Anzahl offener Tickets, Klick öffnet die Ticket-Liste |
| Moderation | Mod-Aktionen der letzten 7 Tage (Verwarnungen, Timeouts, Kicks, Banns …), Klick öffnet die Fallhistorie |
| Minecraft | Spieler online und „x/y Server online“ – nur wenn das [Minecraft-Modul](GrumpyMinecraft) an ist und Server konfiguriert sind |
| Bot-Laufzeit | Uptime des Bots und aktueller Gateway-Ping |

Zusätzlich wird die Zahl laufender Verlosungen angezeigt.

## Entwicklung (Trends)

Das Diagramm **Entwicklung** zeigt, wie sich dein Server entwickelt:

- Reiter **Aktivität**, **Mitglieder** und **Moderation**
- Zeitraum **7**, **14**, **30** oder **90 Tage** (Standard 30)
- Kacheln **Beitritte (7 Tage)**, **Austritte (7 Tage)**, **Befehle (7 Tage)**, **Nachrichten (7 Tage)** jeweils mit Vergleich zur Vorwoche und Mini-Verlauf
- „Mitglieder diese Woche“ als Veränderung

![Karte „Entwicklung“ mit Wochenkacheln und 30-Tage-Verlauf](images/dashboard/uebersicht-trends.webp)

*Beispieldaten: Karte „Entwicklung“ mit Wochenkacheln und 30-Tage-Verlauf*

![Kennzahlen und Entwicklung auf dem Smartphone](images/dashboard/mobil-trends.webp)

*Beispieldaten: Kennzahlen und Entwicklung auf dem Smartphone*

### Woher die Zahlen kommen

Grumpy zählt im laufenden Betrieb pro Server und Tag (UTC):

| Wert | Gezählt wird |
|---|---|
| Beitritte / Austritte | jedes Betreten/Verlassen des Servers |
| Nachrichten | Nachrichten von Menschen (Bots zählen nicht) |
| Befehle | erfolgreich ausgeführte Slash-Befehle |
| Mitglieder | Mitgliederzahl zum Zeitpunkt des Speicherns |
| Moderation | aus der Fallhistorie (Einträge pro Tag) |

Die Zähler liegen im Speicher und werden **alle 5 Minuten** sowie beim sauberen Herunterfahren in die Datenbank (Tabelle `DailyStat`) geschrieben. Stürzt der Bot ab, fehlen höchstens die letzten Minuten.

> Die Zählung läuft erst, seit das Dashboard aktiv ist. Direkt nach der Einrichtung steht „Noch keine Daten – die Zählung beginnt mit diesem Update.“ – die Trends füllen sich mit jedem Tag. Die Statistik wird nur gesammelt, wenn das Dashboard eingeschaltet ist.

## Minecraft-Server

Ist das [Minecraft-Modul](GrumpyMinecraft) aktiv, listet die Übersicht auf dem **Hauptserver** alle Server mit Status (**Online**, **Offline**, **Startet**, **Fährt herunter**, **Unbekannt**) und Spielerzahl. Details und Steuerung: [Dashboard: Minecraft](Dashboard-Minecraft).

## Letzte Aktivität

Die letzten 20 Ereignisse, neueste zuerst:

- Mod-Aktionen („*Moderator* · warn für *Nutzer*“)
- Tickets geöffnet und geschlossen
- Verlosungen gestartet und beendet
- Änderungen im Dashboard („*Name* hat im Dashboard *Bereich* geändert“) – siehe [Audit-Log](Dashboard-Audit-Log)

![„Letzte Aktivität“ mit Tickets, Moderation, Verlosungen und Dashboard-Änderungen](images/dashboard/audit-aktivitaet.webp)

*Beispieldaten: „Letzte Aktivität“ mit Tickets, Moderation, Verlosungen und Dashboard-Änderungen*

Du siehst nur, was du auch sonst sehen dürftest: Mod-Aktionen nur mit Zugriff auf „Moderation und Fälle“, Tickets nur mit „Tickets“, Verlosungen nur mit „Verlosungen“, Dashboard-Änderungen nur als Administrator. Namen werden aufgelöst, Ehemalige sind gekennzeichnet. Ist noch nichts passiert: „Noch keine Aktivität — hier erscheinen neue Tickets, Moderationsaktionen, Verlosungen und Änderungen im Dashboard.“

## Häufige Probleme

**„+N diese Woche“ fehlt** – Der Bot hat noch nicht genug Mitglieder im Cache (z. B. kurz nach dem Start auf großen Servern). Die Zahl erscheint, sobald mindestens 90 % geladen sind.

**Trends bleiben leer** – Das Dashboard war bisher aus oder wurde gerade erst eingeschaltet. Die Zählung startet mit dem Dashboard.

## Siehe auch

- [Dashboard – Einstieg & Zugriff](Dashboard)
- [Einstellungen](Dashboard-Settings)
