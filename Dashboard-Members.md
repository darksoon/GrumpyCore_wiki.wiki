# Dashboard: Mitglieder & Moderation

> 🇬🇧 [English version](Dashboard-Members-EN)

Diese Seite beschreibt die Menügruppen **Verwalten** (Tickets, Fallhistorie, Verlosungen) und **Mitglieder & Moderation** (Level & XP, Rollen auf Zeit, Einladungen, Sternwand, Vorschläge, Geburtstage, Radio). Die Minecraft-Seite aus „Verwalten“ hat eine eigene Seite: [Dashboard: Minecraft](Dashboard-Minecraft).

Alle Seiten gibt es auf jedem Server, die Daten sind je Server getrennt.

## Grundregel: Bereich + Discord-Recht

Zum **Ansehen** reicht der jeweilige Bereich mit „Lesen“ ([Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte)). Für **Aktionen** brauchst du „Bearbeiten“ **und** dasselbe Discord-Recht wie beim passenden Slash-Befehl. Fehlt es, zeigt die Seite „Nur lesend — dir fehlt dafür das Recht „…“.“ Serverinhaber und Administratoren dürfen immer alles.

Mitglieder wählst du über ein Suchfeld aus („Name oder ID eingeben …“). Dauern gibst du wie im Befehl ein: `30m`, `2h`, `7d` oder `1w`.

Jede Aktion landet im [Audit-Log](Dashboard-Audit-Log) und – bei Moderationsaktionen – wie gewohnt im Mod-Log.

## Übersicht der Aktionen

| Seite | Aktion | Benötigtes Discord-Recht |
|---|---|---|
| Tickets | ansehen | Ticket- oder Transkript-Kanal sehen (Admins: alle) |
| Tickets | Übernehmen / Freigeben | Staff-Rolle der Ticket-Kategorie (wie der Button) |
| Tickets | Schließen, Mitglied hinzufügen/entfernen | Server verwalten |
| Fallhistorie | Verwarnung aufheben | Mitglieder moderieren |
| Fallhistorie | Verwarnen, Timeout | Mitglieder moderieren |
| Fallhistorie | Kicken | Mitglieder kicken |
| Fallhistorie | Bannen, Temporär bannen | Mitglieder bannen |
| Verlosungen | starten, beenden, neu auslosen | Bereich „Verlosungen: Bearbeiten“ |
| Level & XP | XP anpassen, XP-Boost, Belohnungsrollen | Server verwalten (Belohnungsrollen nur Hauptserver) |
| Rollen auf Zeit | vergeben, verlängern, entziehen | Rollen verwalten |
| Einladungen | Bonus vergeben | Server verwalten |
| Sternwand | Eintrag entfernen | Nachrichten verwalten |
| Vorschläge | Status ändern | Server verwalten oder Staff-Rolle aus den Vorschlags-Einstellungen |
| Geburtstage | Geburtstag entfernen | Server verwalten |
| Radio | Sender wechseln, Dauerradio steuern | Server verwalten |

---

## Verwalten

### Tickets

„Alle Tickets mit Formular, Bewertung und Transkript.“

- Filter **Alle / Offen / Geschlossen** und Suche nach „#Nummer, Name, ID oder Schließgrund“.
- Die Detailansicht zeigt **Ersteller**, **Kategorie**, **Status**, **Erstellt**, **Geschlossen**, **Übernommen von**, **Schließgrund**, **Bewertung**, **Formular-Antworten** und das **Transkript**.
- Du siehst nur Tickets, deren Ticket-Kanal oder Transkript-Kanal du in Discord sehen darfst. Administratoren sehen alle.
- Das Transkript wird aus der gespeicherten Transkript-Nachricht geladen und abgeschirmt angezeigt. Es gibt es nur für Tickets, die nach Einführung des Dashboards geschlossen wurden. Wurde die Nachricht gelöscht, steht dort „Das Transkript ist nicht mehr abrufbar (Nachricht gelöscht?).“

**Aktionen** bei offenen Tickets: **Übernehmen** / **Freigeben**, **Schließen** (mit Grund; „Das Ticket wird mit Transkript geschlossen und der Kanal nach kurzer Zeit gelöscht.“) und **Mitglied hinzufügen / entfernen**.

Modul: [Tickets](GrumpyTickets).

### Fallhistorie

„Verwarnungen, Timeouts, Kicks und Banns – durchsuchbar nach Nutzer.“

- Suche nach Nutzername oder Discord-ID, Filter nach Art (**Verwarnung**, **Timeout**, **Kick**, **Bann**, **Entbannung**, **Timeout beendet**, **Verwarnung aufgehoben**) und nach aktiv/inaktiv.
- Jeder Fall hat eine ID wie `P-42`. Inaktive Fälle sind mit „(inaktiv)“ markiert, befristete mit „bis *Datum*“.
- **Aufheben** bei einer Verwarnung entspricht `/mod unwarn` und braucht „Mitglieder moderieren“. Ohne dieses Recht steht dort „Du kannst die Fälle ansehen. Zum Aufheben von Verwarnungen brauchst du „Mitglieder moderieren“.“

**Moderationsaktion ausführen**: **Verwarnen**, **Timeout**, **Kicken**, **Bannen**, **Temporär bannen** – mit Mitglied, Grund, Dauer (bei Timeout/Tempbann) und optional „Nachrichten der letzten Tage löschen“. Es gelten dieselben Regeln wie bei `/mod`: deine Rechte, Rollen-Hierarchie, Anti-Nuke und Eskalation. Vor dem Ausführen fragt das Dashboard nach („Wirklich …?“).

Modul: [Moderation](GrumpyMod).

### Verlosungen

„Laufende und vergangene Verlosungen verwalten.“

- Liste **Laufend** und **Beendet** (die letzten 50) mit Preis, Kanal, Gewinnerzahl, Teilnehmern, Ende und „Gestartet von“.
- **Neue Verlosung**: Kanal, **Preis**, **Anzahl Gewinner** (1–20), **Ende**, optional **Nur mit Rolle**.
- **Jetzt beenden** zieht sofort die Gewinner und verkündet sie im Kanal. **Neu auslosen** zieht bei einer beendeten Verlosung neue Gewinner. Beides entspricht `/giveaway end` bzw. `/giveaway reroll`.

Modul: [Verlosungen](GrumpyGiveaways).

---

## Mitglieder & Moderation

### Level & XP

„Rangliste, XP anpassen, XP-Boost und Belohnungsrollen.“

- **Rangliste** mit Zeitraum **Gesamt**, **Woche** oder **Monat** und Suche nach Mitgliedern.
- **XP anpassen**: **Hinzufügen**, **Abziehen**, **Setzen auf** oder **Zurücksetzen** – wie `/xp give|take|set|reset`. Danach siehst du den neuen Stand und den Level-Wechsel.
- **XP-Boost**: **Faktor** (0,1–10) und Dauer, **Boost starten** / **Boost beenden** – wie `/xp boost` und `/xp boost-stop`.
- **Belohnungsrollen**: Ab welchem Level welche Rolle vergeben wird. Sie gelten global (`leveling.yml`) und lassen sich nur auf dem Hauptserver ändern. Neue Rollen müssen unter deiner höchsten Rolle liegen; Rollen mit Team-Rechten dürfen nur Administratoren eintragen. Ob niedrigere Belohnungen erhalten bleiben, regelt `stackRoles`.

Modul: [Level & XP](GrumpyLeveling).

### Rollen auf Zeit

„Befristete Rollen vergeben, verlängern und entziehen — mit denselben Regeln wie /temprole.“

- Liste aller aktiven Temp-Rollen mit Mitglied, Rolle, **Läuft ab** und Grund.
- **Rolle vergeben / verlängern**: Mitglied, Rolle, Dauer, Grund. Vergibst du dieselbe Rolle erneut, wird die Laufzeit verlängert.
- **Entziehen** nimmt die Rolle sofort weg.

Modul: [Rollen auf Zeit](GrumpyTempRoles).

### Einladungen

„Wer hat wie viele Mitglieder eingeladen (echte + Bonus-Einladungen).“

- Rangliste (Top 100) mit **Echt**, **Bonus** und **Gesamt**.
- **Bonus-Einladungen vergeben**: positiv = gutschreiben, negativ = abziehen (max. ±10 000). Der Bonus zählt für Einladungs-Belohnungsrollen – wie `/invites bonus`.

Modul: [Einladungen](GrumpyInvites).

### Sternwand

„Die meistgesternten Nachrichten.“

- Zeitraum **Gesamt**, **30 Tage** oder **7 Tage**, Kennzahlen (Einträge, Sterne, Top-Autor) und die Top 50 mit Link **Öffnen**.
- **Entfernen**: Der Eintrag wird dauerhaft gesperrt und die Nachricht auf der Sternwand gelöscht. Neue Sterne posten ihn nicht erneut – wie `/starboard remove`.

Modul: [Sternwand](GrumpyStarboard).

### Vorschläge

„Community-Vorschläge sichten und Status setzen — der Autor wird wie beim Befehl benachrichtigt.“

- Filter nach Status: **Offen**, **Angenommen**, **Abgelehnt**, **In Arbeit**, **Umgesetzt**.
- **Status ändern** mit optionaler Notiz – wie `/suggestion status`.

Modul: [Vorschläge](GrumpySuggestions).

### Geburtstage

„Alle eingetragenen Geburtstage, sortiert nach dem nächsten.“ Mit „heute“, „morgen“ oder „in N Tagen“. **Entfernen** löscht den Eintrag eines Mitglieds.

Modul: [Geburtstage](GrumpyBirthdays).

### Radio

„Was läuft gerade, Sender wechseln und das Dauerradio steuern.“

- **Läuft gerade**: Sender, Kanal, Hörerzahl, Zustand (spielt, pausiert, „pausiert (niemand hört zu)“, puffert, wartet) und ob es das **Dauerradio** ist oder „Gestartet per /radio“.
- **Sender wechseln** für die laufende Wiedergabe.
- **Dauerradio**: Sprachkanal und Sender wählen, **Einrichten & starten** bzw. **Abschalten** – wie `/radio passive enable|disable`.

Radio *starten* geht nur per `/radio start` aus einem Sprachkanal. Ist das Modul aus, steht dort „Das Musik-Modul ist deaktiviert.“

Modul: [Radio](GrumpyMusic).

## Siehe auch

- [Inhalte & Automationen](Dashboard-Content)
- [Rechtemodell](Permissions)
