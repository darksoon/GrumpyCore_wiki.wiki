# Dashboard: Mitglieder & Moderation

> 🇬🇧 [English version](Dashboard-Members-EN)

Diese Seite beschreibt die Menügruppen **Verwalten** (Tickets, Fallhistorie, Verlosungen) und **Mitglieder & Moderation** (Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio). Eigene Seiten haben die Minecraft-Seite aus „Verwalten“ ([Dashboard: Minecraft](Dashboard-Minecraft)) sowie die Menüpunkte **Mitglieder** ([Dashboard: Mitglieder](Dashboard-Member-Profiles)) und **Rollen** ([Dashboard: Rollen](Dashboard-Roles)).

Alle Seiten gibt es auf jedem Server, die Daten sind je Server getrennt.

## Grundregel: Bereich + Discord-Recht

Zum **Ansehen** reicht der jeweilige Bereich mit „Lesen“ ([Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte)). Für **Aktionen** brauchst du „Bearbeiten“ **und** dasselbe Discord-Recht wie beim passenden Slash-Befehl. Fehlt es, zeigt die Seite „Nur lesend — dir fehlt dafür das Recht „…“.“ Serverinhaber und Administratoren dürfen immer alles.

Mitglieder wählst du über ein Suchfeld aus („Name oder ID eingeben …“). Die Suche findet auch Mitglieder, die Grumpy gerade nicht im Speicher hat. Dauern gibst du wie im Befehl ein: `30m`, `2h`, `7d` oder `1w`.

**Namen statt IDs:** Alle Listen (Rangliste, Fälle, Tickets, Verlosungen, Übersicht …) zeigen Namen und Avatare. Fehlende Mitglieder lädt Grumpy vor dem Anzeigen nach. Wer den Server verlassen hat, erscheint ausgegraut mit dem Abzeichen **ehemalig**; lässt sich eine ID gar nicht auflösen, steht dort „Unbekannter Nutzer“ (die ID siehst du im Tooltip). Ein Klick auf einen Namen öffnet das [Mitgliederprofil](Dashboard-Member-Profiles).

Jede Aktion landet im [Audit-Log](Dashboard-Audit-Log) und – bei Moderationsaktionen – wie gewohnt im Mod-Log.

## Übersicht der Aktionen

| Seite | Aktion | Benötigtes Discord-Recht |
|---|---|---|
| Tickets | ansehen | Ticket- oder Transkript-Kanal sehen (Admins: alle) |
| Tickets | Übernehmen / Freigeben | Staff-Rolle der Ticket-Kategorie (wie der Button) |
| Tickets | Schließen, Mitglied hinzufügen/entfernen | Server verwalten (nur bei Tickets, die du sehen darfst) |
| Tickets | Ticket-Panel neu posten | Server verwalten |
| Fallhistorie | Verwarnung aufheben | Mitglieder moderieren |
| Fallhistorie | Verwarnen, Timeout | Mitglieder moderieren |
| Fallhistorie | Kicken | Mitglieder kicken |
| Fallhistorie | Bannen, Temporär bannen | Mitglieder bannen |
| Verlosungen | starten, beenden, neu auslosen | Bereich „Verlosungen: Bearbeiten“ |
| Level & XP | XP anpassen, XP-Boost, Belohnungsrollen | Server verwalten (Belohnungsrollen nur Hauptserver; eigenes Konto nicht begünstigen) |
| Rollen auf Zeit | vergeben, verlängern, entziehen | Rollen verwalten |
| Einladungen | Bonus vergeben | Server verwalten (kein positiver Bonus an dich selbst) |
| Sternwand | Eintrag entfernen | Nachrichten verwalten |
| Vorschläge | Status ändern | Server verwalten oder Staff-Rolle aus den Vorschlags-Einstellungen |
| Geburtstage | Geburtstag entfernen | Server verwalten |
| Radio | Sender wechseln, Dauerradio steuern | Server verwalten |
| Radio | eigene Sender anlegen, bearbeiten, löschen, testen | Server verwalten, nur Hauptserver |
| Mitglieder | Liste und Profile ansehen | Bereich „Mitgliederprofile“ – siehe [Dashboard: Mitglieder](Dashboard-Member-Profiles) |
| Rollen | anlegen, bearbeiten, verschieben, löschen, vergeben | Rollen verwalten – siehe [Dashboard: Rollen](Dashboard-Roles) |

---

## Verwalten

### Tickets

„Alle Tickets, die du sehen darfst — mit den Formularantworten beim Öffnen, der Bewertung am Ende und dem gespeicherten Gesprächsverlauf.“

![Ticketliste mit Status, Bewertung und Ticket-Panels](images/dashboard/tickets.webp)

*Beispieldaten: Ticketliste mit Status, Bewertung und Ticket-Panels*

![Offenes Ticket mit Aktionen und Formularantworten](images/dashboard/ticket-offen-aktionen.webp)

*Beispieldaten: Offenes Ticket mit Aktionen und Formularantworten*

![Geschlossenes Ticket mit Bewertung und eingeblendetem Transkript](images/dashboard/ticket-transkript.webp)

*Beispieldaten: Geschlossenes Ticket mit Bewertung und eingeblendetem Transkript*

- Filter **Alle / Offen / Geschlossen** und Suche nach „#Nummer, Name, ID oder Schließgrund“.
- Die Detailansicht zeigt **Ersteller**, **Kategorie**, **Status**, **Erstellt**, **Geschlossen**, **Übernommen von**, **Schließgrund**, **Bewertung**, **Formular-Antworten** und das **Transkript**.
- Du siehst nur Tickets, deren Ticket-Kanal oder Transkript-Kanal du in Discord sehen darfst. Administratoren sehen alle.
- Das Transkript wird aus der gespeicherten Transkript-Nachricht geladen und abgeschirmt angezeigt. Es gibt es nur für Tickets, die nach Einführung des Dashboards geschlossen wurden. Wurde die Nachricht gelöscht, steht dort „Das Transkript ist nicht mehr abrufbar (Nachricht gelöscht?).“

**Aktionen** bei offenen Tickets: **Übernehmen** / **Freigeben**, **Schließen** (mit Grund; „Das Ticket wird mit Transkript geschlossen und der Kanal nach kurzer Zeit gelöscht.“) und **Mitglied hinzufügen / entfernen**. Diese Aktionen gehen – wie die Detailansicht – nur bei Tickets, deren Kanal oder Transkript du sehen darfst.

#### Ticket-Panels neu posten

Unter der Ticket-Liste steht der Kasten **Ticket-Panels**: „Ein Panel ist die Nachricht mit dem Knopf zum Ticket-Öffnen. „Neu posten“ stellt sie im eingestellten Kanal wieder her, z. B. nachdem sie gelöscht wurde oder nach geänderten Einstellungen.“ Jedes Panel steht dort mit Name, Kennung und Kanal; deaktivierte Panels tragen das Abzeichen „deaktiviert“ und lassen sich nicht posten.

**Neu posten** entspricht `/tickets setup-panel` und braucht den Bereich **Tickets** („Bearbeiten“) plus „Server verwalten“. Das Ergebnis erscheint als Meldung über der Liste und im [Audit-Log](Dashboard-Audit-Log) („Panel neu gepostet“). In 2.1.0 lieferte der Kasten für alle einen Rechtefehler, seit 2.1.1 funktioniert er.

Modul: [Tickets](GrumpyTickets).

### Fallhistorie

„Jede Verwarnung, jeder Timeout, Kick und Bann mit Grund und Moderator. Suche nach einer Person, um ihre Vorgeschichte zu sehen, oder führe direkt eine Aktion aus.“

![Fallhistorie mit Verwarnungen, Timeouts, Kicks und Banns](images/dashboard/faelle.webp)

*Beispieldaten: Fallhistorie mit Verwarnungen, Timeouts, Kicks und Banns*

![Dialog „Moderationsaktion ausführen“ mit Timeout](images/dashboard/faelle-aktion.webp)

*Beispieldaten: Dialog „Moderationsaktion ausführen“ mit Timeout*

- Suche nach Nutzername oder Discord-ID, Filter nach Art (**Verwarnung**, **Timeout**, **Kick**, **Bann**, **Entbannung**, **Timeout beendet**, **Verwarnung aufgehoben**) und nach aktiv/inaktiv.
- Jeder Fall hat eine ID wie `P-42`. Inaktive Fälle sind mit „(inaktiv)“ markiert, befristete mit „bis *Datum*“.
- **Aufheben** bei einer Verwarnung entspricht `/mod unwarn` und braucht „Mitglieder moderieren“. Ohne dieses Recht steht dort „Du kannst die Fälle ansehen. Zum Aufheben von Verwarnungen brauchst du „Mitglieder moderieren“.“

**Moderationsaktion ausführen**: **Verwarnen**, **Timeout**, **Kicken**, **Bannen**, **Temporär bannen** – mit Mitglied, Grund, Dauer (bei Timeout/Tempbann) und optional „Nachrichten der letzten Tage löschen“. Es gelten dieselben Regeln wie bei `/mod`: deine Rechte, Rollen-Hierarchie, Anti-Nuke und Eskalation. Vor dem Ausführen fragt das Dashboard nach („Wirklich …?“).

Modul: [Moderation](GrumpyMod).

### Verlosungen

„Laufende und vergangene Verlosungen. Du kannst eine Verlosung vorzeitig beenden oder für eine beendete neue Gewinner ziehen.“

![Verlosungen: neue Verlosung, laufende und beendete](images/dashboard/verlosungen.webp)

*Beispieldaten: Verlosungen: neue Verlosung, laufende und beendete*

- Liste **Laufend** und **Beendet** (die letzten 50) mit Preis, Kanal, Gewinnerzahl, Teilnehmern, Ende und „Gestartet von“.
- **Neue Verlosung**: Kanal, **Preis**, **Anzahl Gewinner** (1–20), **Ende**, optional **Nur mit Rolle**.
- **Jetzt beenden** zieht sofort die Gewinner und verkündet sie im Kanal. **Neu auslosen** zieht bei einer beendeten Verlosung neue Gewinner. Beides entspricht `/giveaway end` bzw. `/giveaway reroll`.

Modul: [Verlosungen](GrumpyGiveaways).

---

## Mitglieder & Moderation

### Level & XP

„Wer wie viel XP gesammelt hat, XP von Hand anpassen, einen serverweiten XP-Boost starten und festlegen, welche Rolle es ab welchem Level gibt.“

![Level & XP: Rangliste, XP anpassen, XP-Boost und Belohnungsrollen](images/dashboard/leveling-rangliste.webp)

*Beispieldaten: Level & XP: Rangliste, XP anpassen, XP-Boost und Belohnungsrollen*

- **Rangliste** mit Zeitraum **Gesamt**, **Woche** oder **Monat** und Suche nach Mitgliedern.
- **XP anpassen**: **Hinzufügen**, **Abziehen**, **Setzen auf** oder **Zurücksetzen** – wie `/xp give|take|set|reset`. Steigt jemand dadurch auf, gibt es die Level-Up-Nachricht und die fälligen Belohnungsrollen; fällt er ab, verliert er Belohnungsrollen, die er nicht mehr verdient. Danach siehst du den neuen Stand und den Level-Wechsel. **Hinzufügen** und **Setzen auf** für dein eigenes Konto lehnt das Dashboard ab („Dein eigenes Konto kannst du hier nicht begünstigen – das muss jemand anderes tun.“), außer du bist Serverinhaber.
- **XP-Boost**: **Faktor (0,1–10)** und Dauer, **Boost starten** / **Boost beenden** – wie `/xp boost` und `/xp boost-stop`. Der Boost vervielfacht für begrenzte Zeit die XP **aller** Mitglieder (Nachrichten und Sprachkanal) und wird mit Kanal- und Rollen-Faktoren multipliziert; Kanäle mit Faktor 0 bleiben bei 0. Es läuft immer nur ein Boost – ein neuer ersetzt den alten. Beispiel: Faktor 2 macht aus einer Nachricht mit 20 XP 40 XP.
- **Belohnungsrollen**: Ab welchem Level welche Rolle vergeben wird. Sie gelten global (`leveling.yml`) und lassen sich nur auf dem Hauptserver ändern. Neue Rollen müssen unter deiner höchsten Rolle liegen; Rollen mit Team-Rechten dürfen nur Administratoren eintragen. Ob frühere Belohnungsrollen beim Aufstieg erhalten bleiben, regelt die Einstellung **Rollen stapeln** (`stackRoles`).

Modul: [Level & XP](GrumpyLeveling).

### Rollen auf Zeit

„Rollen, die nach einer festen Zeit automatisch wieder entfernt werden (z. B. „Event-Gewinner“ für 7 Tage). Gleiche Person und gleiche Rolle verlängert die Laufzeit. Es gelten dieselben Regeln wie bei /temprole.“

![Rollen auf Zeit mit Ablaufdatum](images/dashboard/temp-rollen.webp)

*Beispieldaten: Rollen auf Zeit mit Ablaufdatum*

- Liste aller aktiven Temp-Rollen mit Mitglied, Rolle, **Läuft ab** und Grund.
- **Rolle vergeben / verlängern**: Mitglied, Rolle, Dauer, Grund. Vergibst du dieselbe Rolle erneut, wird die Laufzeit verlängert.
- **Entziehen** nimmt die Rolle sofort weg.

Modul: [Rollen auf Zeit](GrumpyTempRoles).

### Einladungen

„Wer wie viele Mitglieder eingeladen hat. „Echt“ zählt nur Eingeladene, die noch da sind und kein verdächtig neues Konto haben; „Bonus“ sind von Hand vergebene Punkte.“

![Einladungs-Rangliste mit echten und Bonus-Einladungen](images/dashboard/einladungen.webp)

*Beispieldaten: Einladungs-Rangliste mit echten und Bonus-Einladungen*

- Rangliste (Top 100) mit **Echt**, **Bonus** und **Gesamt**.
- **Bonus-Einladungen vergeben**: positiv = gutschreiben, negativ = abziehen (max. ±10 000). Der Bonus zählt wie echte Einladungen – auch für Einladungs-Belohnungsrollen – wie `/invites bonus`. Dir selbst kannst du hier keinen positiven Bonus geben (außer als Serverinhaber).

Modul: [Einladungen](GrumpyInvites).

### Sternwand

„Nachrichten mit genug ⭐-Reaktionen landen automatisch auf der Sternwand. Hier siehst du die beliebtesten und kannst Einträge dauerhaft sperren.“

![Sternwand mit Statistik und Einträgen](images/dashboard/sternwand.webp)

*Beispieldaten: Sternwand mit Statistik und Einträgen*

- Zeitraum **Gesamt**, **30 Tage** oder **7 Tage**, Kennzahlen (Einträge, Sterne, Top-Autor) und die Top 50 mit Link **Öffnen**.
- **Entfernen**: Der Eintrag wird dauerhaft gesperrt und die Nachricht auf der Sternwand gelöscht. Neue Sterne posten ihn nicht erneut – wie `/starboard remove`.

Modul: [Sternwand](GrumpyStarboard).

### Vorschläge

„Vorschläge aus der Community sichten und beantworten. Beim Statuswechsel wird die Vorschlagsnachricht aktualisiert und der Autor per Privatnachricht benachrichtigt.“

![Vorschläge mit Status und Notizen](images/dashboard/vorschlaege.webp)

*Beispieldaten: Vorschläge mit Status und Notizen*

- Filter nach Status: **Offen**, **Angenommen**, **Abgelehnt**, **In Arbeit**, **Umgesetzt**.
- **Status ändern** mit optionaler Notiz – wie `/suggestion status`.

Modul: [Vorschläge](GrumpySuggestions).

### Geburtstage

„Alle per /birthday eingetragenen Geburtstage, der nächste zuerst. Am Tag selbst gratuliert Grumpy im eingestellten Kanal.“ Mit „heute“, „morgen“ oder „in N Tagen“. **Entfernen** löscht den Eintrag eines Mitglieds.

![Geburtstagsliste, nächster zuerst](images/dashboard/geburtstage.webp)

*Beispieldaten: Geburtstagsliste, nächster zuerst*

Modul: [Geburtstage](GrumpyBirthdays).

### Radio

„Was gerade läuft, Sender wechseln, das Dauerradio einrichten und eigene Sender hinzufügen.“

![Radio: laufender Sender, Dauerradio und Senderliste](images/dashboard/radio.webp)

*Beispieldaten: Radio: laufender Sender, Dauerradio und Senderliste*

- **Läuft gerade**: Sender, Kanal, Hörerzahl, Zustand (spielt, pausiert, „pausiert (niemand hört zu)“, puffert, wartet) und ob es das **Dauerradio** ist oder „Gestartet per /radio“.
- **Sender wechseln** für die laufende Wiedergabe. Seit 2.2.1 prüft Grumpy den neuen Sender vorher (Adresse, Sicherheitsprüfung, Antwort, Audio). Ist er nicht erreichbar, läuft der bisherige Sender weiter und es erscheint z. B. „… ist gerade nicht erreichbar: die Stream-Adresse existiert nicht mehr (Sender eingestellt oder umgezogen?). Der bisherige Sender läuft weiter.“ – dann die URL unter **Sender** korrigieren oder den Sender löschen.
- **Dauerradio**: Sprachkanal und Sender wählen, **Einrichten & starten** bzw. **Abschalten** – wie `/radio passive enable|disable`.

Radio *starten* geht nur per `/radio start` aus einem Sprachkanal. Ist das Modul aus, steht dort „Das Musik-Modul ist deaktiviert.“

#### Eigene Sender

Der Kasten **Sender**: „Diese Sender stehen bei /radio start, beim Dauerradio und beim Senderwechsel zur Auswahl. Neue Sender sind sofort überall verfügbar.“

![Sender bearbeiten mit erfolgreichem „Stream testen“](images/dashboard/radio-sender-test.webp)

*Beispieldaten: Sender bearbeiten mit erfolgreichem „Stream testen“*

- Die Liste zeigt alle Sender mit Name, Kürzel, Beschreibung und Farbe. **Standard** markiert die mitgelieferten Sender (TechnoBase.FM, HardBase.FM, HouseTime.FM, TranceBase.FM), **Dauerradio** den Sender, den das Dauerradio spielt.
- **Sender hinzufügen** / Stift-Symbol öffnet das Formular:

| Feld | Bedeutung |
|---|---|
| Name | So heißt der Sender in `/radio` und im Dashboard (max. 80 Zeichen). |
| Kürzel | Wird bei `/radio start` mitgegeben, z. B. `radio-bob`. 1–32 Zeichen, nur `a–z`, `0–9`, `-` und `_`. Leer lassen: wird aus dem Namen gebildet. Später nicht mehr änderbar. |
| Stream-URL | Direkter Audio-Link (MP3/AAC/OGG, z. B. von der „Streamlinks“-Seite des Senders) – keine Webseite. Nur `http(s)`, keine Zugangsdaten in der URL, der Server muss öffentlich erreichbar sein. |
| Kurzbeschreibung | Erscheint in `/radio list`, max. 100 Zeichen. |
| Farbe | Farbstreifen der Radio-Nachricht in Discord (`#RRGGBB`). |

- **Stream testen** verbindet sich kurz mit der URL (höchstens 6 Sekunden, Weiterleitungen werden einzeln geprüft) und meldet „Stream erreichbar“ mit Sendername und Bitrate, sofern der Sender sie mitschickt – oder „Stream nicht nutzbar: …“ mit dem Grund (z. B. kein Audiostream, HTTP-Fehler, keine Daten, internes Ziel).
- Beim Speichern prüft Grumpy die URL erneut; bei einer internen oder nicht auflösbaren Adresse wird nicht gespeichert. Höchstens **50 Sender**.
- **Geschützte Sender** – nicht löschbar sind: der **letzte** verbleibende Sender, der Sender des **Dauerradios** („Wähle dort erst einen anderen Sender.“) und der Sender, der **gerade läuft** („Wechsle erst den Sender oder stoppe das Radio.“).

Gespeichert werden die Sender in `configs/modules/music.yml` unter `presets` – dieselbe Liste, die du auch im Einstellungs-Editor unter **Module → Radio** siehst. Weil sie global gilt, lassen sich Sender **nur auf dem Hauptserver** und nur mit „Server verwalten“ bearbeiten („Sender gelten für den ganzen Bot und lassen sich nur auf dem Hauptserver bearbeiten.“). Jede Änderung landet im [Audit-Log](Dashboard-Audit-Log).

Modul: [Radio](GrumpyMusic).

## Siehe auch

- [Dashboard: Mitglieder](Dashboard-Member-Profiles) · [Dashboard: Rollen](Dashboard-Roles)
- [Inhalte & Automationen](Dashboard-Content)
- [Rechtemodell](Permissions)
