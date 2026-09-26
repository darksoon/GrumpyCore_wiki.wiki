# Befehlsübersicht

> 🇬🇧 [English version](Command-Reference-EN)

Alle Slash-Befehle von Grumpy (Stand 2.2.1), gruppiert wie in der Seitenleiste. Details, Optionen und Beispiele stehen auf der jeweiligen Modulseite.

„Wer darf“ nennt das Discord-Recht, das Grumpy verlangt. Server-Admins können in **Servereinstellungen → Integrationen → Grumpy** die Sichtbarkeit von Befehlen weiter einschränken; Grumpys eigene Prüfungen gelten trotzdem. Mehr dazu im [Rechtemodell](Permissions).

Befehle eines abgeschalteten Moduls (`addons.<modul>: false`) sind nicht registriert. Die [News](GrumpyNews) laufen ohne Slash-Befehl per DM.

## Allgemein

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/ping` | Alle | Zeigt die Latenz des Bots (nur für dich sichtbar). |
| `/botstatus` | Server verwalten | Zeigt Latenz, Laufzeit, Speicher, aktive Module und Kennzahlen (Tickets, Fälle, XP, Vorschläge, Umfragen, Sternwand) – nur für dich sichtbar. |

## Moderation & Sicherheit

### [Moderation](GrumpyMod)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/mod warn user reason` | Mitglieder moderieren | Verwarnung mit Fall-ID, Eintrag im Mod-Log, danach Eskalationsprüfung |
| `/mod kick user [reason]` | Mitglieder kicken | Kickt das Mitglied |
| `/mod ban user [reason] [delete-days]` | Mitglieder bannen | Dauerhafter Bann; `delete-days` (0–7) löscht Nachrichten der letzten Tage |
| `/mod tempban user duration [reason] [delete-days]` | Mitglieder bannen | Bann auf Zeit (höchstens 365 Tage), automatische Entbannung nach Ablauf |
| `/mod mute user duration [reason]` | Mitglieder moderieren | Discord-Timeout (höchstens 28 Tage) |
| `/mod unmute user` | Mitglieder moderieren | Hebt den Timeout auf und markiert offene Mute-Fälle als erledigt |
| `/mod unban user-id [reason]` | Mitglieder bannen | Entbannt per User-ID und schließt offene Bann-Fälle |
| `/mod unwarn id` | Mitglieder moderieren | Hebt eine aktive Verwarnung auf (Fall-ID ohne `P-`) |
| `/mod history user` | Mitglieder moderieren | Zeigt alle Fälle eines Mitglieds (🟢 aktiv, ⚫ inaktiv) |
| `/mod note user note` | Mitglieder moderieren | Interne Notiz ohne Strafe und ohne DM; zählt nicht zur Eskalation |
| `/mod softban user [reason] [delete-days]` | Mitglieder bannen | Bann + sofortige Entbannung: wirkt wie ein Kick und löscht Nachrichten (Standard: 1 Tag) |
| `/mod clear count` | Nachrichten verwalten | Löscht die letzten 1–100 Nachrichten im Kanal (nur jünger als 14 Tage) |
| `/mod purge scan [user] [bots] [contains] [attachments]` | Nachrichten verwalten | Durchsucht die letzten 1–200 Nachrichten und löscht nur passende |
| `/mod slowmode seconds [channel]` | Kanäle verwalten (im Zielkanal) | Setzt den Slowmode (0 = aus, max. 21600 s) |
| `/mod nuke` | Kanäle verwalten | Setzt den aktuellen Kanal zurück (Klon + Löschen des Originals), mit Bestätigung |
| `/mod reload` | Server verwalten | Liest `mod.yml` neu ein |
| `/mod modlog-search [user] [moderator] [type] [days]` | Mitglieder moderieren | Durchsucht die Fallhistorie, zeigt bis zu 25 Treffer |
| `/mod modlog-export [user] [type] [days]` | Mitglieder moderieren | Exportiert die Fallhistorie als CSV-Datei |
| `/report user reason [proof]` | Alle | Meldet ein Mitglied an das Team, optional mit Beweis-Anhang |

### [Willkommen](GrumpyWelcome)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/welcome preview` | Server verwalten | Zeigt dir die Begrüßung (Banner oder Embed), als wärst du gerade beigetreten |
| `/welcome preview-leave` | Server verwalten | Zeigt eine zufällige Abschiedsnachricht mit deinem Namen |
| `/welcome preview-verify` | Server verwalten | Zeigt das Verifizierungs-Panel mit Button, ohne es zu posten |
| `/welcome preview-captcha` | Server verwalten | Zeigt ein Beispiel-Bild-CAPTCHA mit Lösung (nur im Bild-Modus) |
| `/welcome setup-verify` | Server verwalten | Postet das Verifizierungs-Panel in `channels.verify` |
| `/welcome force-verify user` | Server verwalten | Verifiziert ein Mitglied sofort ohne CAPTCHA |
| `/welcome reset user` | Server verwalten | Setzt die laufende CAPTCHA-Sitzung und die Wartezeit eines Mitglieds zurück |
| `/welcome clear-lockdown` | Server verwalten | Beendet einen Raid-Lockdown vorzeitig |
| `/welcome set-channel feature channel` | Server verwalten | Setzt den Verifizierungs-Log (`feature: Verify log` → `verification.logChannelId`) |
| `/welcome toggle feature enabled` | Server verwalten | Schaltet Begrüßung (`join`), Abschied (`leave`) oder Verifizierung (`verification`) an/aus |
| `/welcome show` | Server verwalten | Zeigt eine Zusammenfassung der aktuellen Einstellungen |
| `/welcome reload` | Server verwalten | Liest `welcome.yml` neu ein |

## Community & Engagement

### [Level & XP](GrumpyLeveling)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/rank [user]` | Alle | Zeigt die Rang-Karte (Bild) mit Level, XP-Balken und Platz – für dich oder ein anderes Mitglied. |
| `/leaderboard [timeframe] [page]` | Alle | Rangliste mit Blätter-Buttons. `timeframe`: Gesamt, Diese Woche, Dieser Monat. |
| `/xp give user amount` | Server verwalten | Gibt 1 bis 1.000.000 XP. Level und Belohnungsrollen werden angepasst. |
| `/xp take user amount` | Server verwalten | Zieht XP ab. Fällt das Level, entfernt Grumpy Belohnungsrollen oberhalb des neuen Levels. |
| `/xp set user amount` | Server verwalten | Setzt die Gesamt-XP auf einen festen Wert (0 bis 100.000.000). |
| `/xp reset user` | Server verwalten | Setzt die XP eines Mitglieds auf 0. |
| `/xp boost multiplier duration` | Server verwalten | Startet einen serverweiten XP-Boost, z. B. `multiplier:2 duration:2d`. Faktor 0,1–10. Die Meldung ist öffentlich sichtbar. |
| `/xp boost-status` | Server verwalten | Zeigt den aktiven Boost und wann er endet. |
| `/xp boost-stop` | Server verwalten | Beendet den Boost vorzeitig. |
| `/xp season-reset timeframe` | Server verwalten | Postet die Top 10 der Woche bzw. des Monats als „Saison-Abschluss“ und setzt diese Rangliste zurück. Gesamt-XP bleiben unberührt. |

### [Selbst wählbare Rollen](GrumpyReactionRoles)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/reactionrole panel create channel title [description] [color]` | Rollen verwalten | Legt ein neues Panel an (noch nicht gepostet). Farbe als `#RRGGBB`, sonst `defaultColor`. |
| `/reactionrole panel edit panel-id [title] [description] [color]` | Rollen verwalten | Ändert Titel, Beschreibung oder Farbe. Danach neu posten. |
| `/reactionrole panel delete panel-id` | Rollen verwalten | Löscht das Panel samt Discord-Nachricht. |
| `/reactionrole panel deploy panel-id` | Rollen verwalten | Postet das Panel oder aktualisiert die bestehende Nachricht. |
| `/reactionrole panel list` | Rollen verwalten | Alle Panels mit Kanal und Status (gepostet / nicht gepostet). |
| `/reactionrole panel info panel-id` | Rollen verwalten | Details: Gruppen, Rollen, Max. Auswahl, Pflicht-Rolle. |
| `/reactionrole group add panel-id style [label] [max] [required-role] [placeholder]` | Rollen verwalten | Fügt eine Gruppe hinzu. `style`: Buttons oder Dropdown. `max` 0–25. |
| `/reactionrole group remove panel-id group-id` | Rollen verwalten | Entfernt die Gruppe mit allen Rollen. |
| `/reactionrole role add panel-id group-id role [label] [emoji] [description] [style]` | Rollen verwalten | Fügt eine Rolle hinzu. `label` max. 80 Zeichen, `description` max. 100 (nur Dropdown), `style` = Button-Farbe. |
| `/reactionrole role remove panel-id group-id role` | Rollen verwalten | Entfernt die Rolle aus der Gruppe. |

### [Vorschläge](GrumpySuggestions)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/suggestion submit text` | Alle | Reicht einen Vorschlag ein. Länge zwischen `minLength` und `maxLength`, danach gilt der Cooldown. Antwort nur für dich sichtbar mit der Nummer. |
| `/suggestion status id status [note]` | „Server verwalten“ oder eine der `staffRoles` | Setzt den Status (Offen, Angenommen, Abgelehnt, In Arbeit, Umgesetzt), aktualisiert das Embed und schickt dem Autor eine DM (wenn `dmOnStatusChange` an ist). Notiz max. 300 Zeichen. |
| `/suggestion list [status]` | Alle | Zeigt die letzten 15 Vorschläge, optional nach Status gefiltert (nur für dich sichtbar). |
| `/suggestion top [limit]` | Alle | Rangliste nach Stimmen (👍 minus 👎), live aus den Reaktionen gelesen. Betrachtet werden die 50 neuesten Vorschläge; `limit` 1–25, Standard 10. |

### [Umfragen](GrumpyPolls)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/poll create question option1 option2 [option3 … option10] [channel] [duration]` | „Nachrichten verwalten“ (und Schreibrecht im Zielkanal) | Postet die Umfrage im aktuellen oder angegebenen Kanal. Frage max. 256, Antworten max. 80 Zeichen. `duration` in Stunden (0–168); 0 oder leer = die eingestellte Maximaldauer, ohne Maximum unbegrenzt. |
| `/poll end message-id` | „Nachrichten verwalten“ | Beendet die Umfrage sofort (Nachrichten-ID der Umfrage-Nachricht) und zeigt das Ergebnis. |

### [Sternwand](GrumpyStarboard)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/starboard top [timeframe] [limit]` | Alle | Meistgesternte Nachrichten. `timeframe`: Gesamt (`all`) oder dieser Monat (`month`, letzte 30 Tage). `limit` 1–25, Standard 10. |
| `/starboard stats [user]` | Alle | Statistik des Servers (Einträge, Sterne) oder eines Mitglieds (Einträge, Sterne gesamt, bester Eintrag). |
| `/starboard remove message-id` | „Nachrichten verwalten“ | Nimmt eine Nachricht dauerhaft aus der Sternwand. Anzugeben ist die ID der **Original**-Nachricht, nicht die des Sternwand-Posts. Neue Sterne posten sie nicht erneut. |

### [Verlosungen](GrumpyGiveaways)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/giveaway start duration prize [winners] [required-role] [channel]` | „Server verwalten“ (und Schreibrecht im Zielkanal) | Startet die Verlosung. `duration` z. B. `30m`, `1h`, `3d`, `1d12h` (reine Zahl = Minuten, max. 366 Tage). `winners` 1–20, Standard 1. `required-role`: nur Mitglieder mit dieser Rolle können teilnehmen. `channel`: Text- oder Ankündigungskanal, Standard der aktuelle. |
| `/giveaway end id` | „Server verwalten“ | Beendet eine laufende Verlosung sofort und zieht die Gewinner. `id` per Autovervollständigung (Preis). |
| `/giveaway reroll id` | „Server verwalten“ | Lost für eine beendete Verlosung neue Gewinner aus. Die Autovervollständigung zeigt die letzten beendeten. |
| `/giveaway list` | „Server verwalten“ | Listet laufende Verlosungen mit Kanal, Restzeit und Kurz-ID (nur für dich sichtbar). |

### [Events](GrumpyEvents)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/event create title in [description] [max-participants] [channel]` | „Server verwalten“ (und Schreibrecht im Zielkanal) | Legt das Event an. `in` = Zeit bis zum Start, z. B. `2h`, `3d`, `1d12h` (reine Zahl = Minuten). Titel max. 256, Beschreibung max. 1000 Zeichen. `max-participants` 1–1000, leer = unbegrenzt. |
| `/event list` | „Server verwalten“ (Standard-Freigabe) | Listet kommende Events mit Nummer, Kanal und Startzeit (nur für dich sichtbar). |
| `/event cancel id` | Gastgeber des Events oder „Server verwalten“ | Sagt das Event ab und löscht die Nachricht. `id` per Autovervollständigung. |

### [Geburtstage](GrumpyBirthdays)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/birthday set date` | Alle | Speichert deinen Geburtstag. Format `TT.MM`, z. B. `24.12` (auch `24-12` oder `24/12`). Überschreibt einen früheren Eintrag. |
| `/birthday remove` | Alle | Löscht deinen eigenen Eintrag. |
| `/birthday upcoming` | Alle | Geburtstage der nächsten 30 Tage (nur für dich sichtbar). |
| `/birthday reload` | „Server verwalten“ | Lädt `birthdays.yml` neu. |

### [Einladungen](GrumpyInvites)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/invites stats [user]` | Alle | Statistik für dich oder ein Mitglied: Gesamt, Regulär, Bonus, Wieder verlassen, Verdächtig. |
| `/invites leaderboard [limit]` | Alle | Top-Einlader nach Gesamt (Standard 10, max. 25). |
| `/invites bonus user amount` | Server verwalten | Bonus-Einladungen gutschreiben (positiv) oder abziehen (negativ), max. ±10 000, nicht 0. Prüft danach die Belohnungsrollen. |
| `/invites reload` | Server verwalten | Liest `invites.yml` neu ein. |

### [Sprachkanäle](GrumpyVoice)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/voice rename name` | Kanal-Besitzer | Benennt den Kanal um (1–100 Zeichen). Wegen Discords Limit (2 Umbenennungen pro 10 Minuten) gilt ein Cooldown von 5 Minuten. |
| `/voice lock` | Kanal-Besitzer | Sperrt den Kanal – nur noch vertraute Nutzer können beitreten. |
| `/voice unlock` | Kanal-Besitzer | Entsperrt den Kanal – jeder kann beitreten. |
| `/voice limit count` | Kanal-Besitzer | Setzt das Nutzerlimit (0 = unbegrenzt, max. 99). |
| `/voice kick user` | Kanal-Besitzer | Wirft jemanden aus dem Kanal. |
| `/voice trust user` | Kanal-Besitzer | Erlaubt jemandem den Beitritt auch bei gesperrtem Kanal (keine Bots). |
| `/voice untrust user` | Kanal-Besitzer | Nimmt das Vertrauen wieder weg. |
| `/voice transfer user` | Kanal-Besitzer | Überträgt den Besitz an jemanden, der im Kanal ist (keine Bots). |
| `/voice claim` | Mitglied im Kanal | Übernimmt den Besitz – nur wenn der bisherige Besitzer nicht mehr im Kanal ist. |
| `/voice info` | Mitglied im Kanal | Zeigt Besitzer, Mitglieder, Limit, Sperre, Bitrate und vertraute Nutzer. |
| `/voice reload` | Server verwalten | Liest `voice.yml` neu ein. |

### [Radio](GrumpyMusic)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/radio start station` | Alle (in einem Sprachkanal) | Startet den Sender in deinem Sprachkanal. Läuft Grumpy schon in einem anderen Kanal, darf nur „Server verwalten“ ihn herüberholen. |
| `/radio stop` | Hörer im selben Kanal oder Server verwalten | Stoppt das Radio. Das **Dauerradio** darf nur „Server verwalten“ stoppen. |
| `/radio info` | Alle | Zeigt den laufenden Sender. |
| `/radio list` | Alle | Listet alle Sender mit ID und Beschreibung. |
| `/radio reload` | Server verwalten | Liest `music.yml` neu ein. |
| `/radio passive enable channel station` | Server verwalten | Richtet das Dauerradio in einem Sprachkanal ein, speichert es in `music.yml` und startet es. Eine laufende interaktive Session wird dabei beendet. |
| `/radio passive disable` | Server verwalten | Schaltet das Dauerradio ab (auch in `music.yml`). |
| `/radio passive status` | Server verwalten | Zeigt, ob das Dauerradio aktiv ist, Zustand (spielt, pausiert, puffert, wartet), Kanal, Sender und Pause-Verhalten. |

## Support

### [Tickets](GrumpyTickets)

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
| `/ticket close [reason]` | Ersteller oder Team-Rolle der Kategorie | Schließt das Ticket: Transkript, Log, Bewertung, Kanal wird nach kurzer Zeit gelöscht. |
| `/ticket claim` | Team-Rolle der Kategorie | Übernimmt das Ticket (nur wenn die Kategorie „Übernehmen möglich“ hat). |
| `/ticket unclaim` | wer das Ticket übernommen hat | Gibt das Ticket wieder frei. |
| `/ticket info` | alle im Ticket | Ersteller, Kategorie, Status, Übernahme, Öffnungszeit und Formular-Antworten. |
| `/ticket transfer category` | Team-Rolle der Kategorie | Verschiebt das Ticket in eine andere Kategorie **desselben Panels** (Kategorie-ID aus `tickets.yml`). |

### [Hilfe](GrumpyHelp)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/help show` | Alle | Zeigt den Help-Hub privat (nur für dich sichtbar). |
| `/help module name` | Alle | Befehlsliste eines Moduls (Autovervollständigung, nur aktive Module). Team-Befehle nur mit Moderationsrechten. |
| `/help redeploy` | Server verwalten | Postet den Hub neu in `channels.help`. Die alte Nachricht wird erst gelöscht, wenn die neue steht. |
| `/help reload` | Server verwalten | Lädt `help.yml` neu und aktualisiert den bestehenden Hub. |

## Benachrichtigungen & Feeds

### [Ankündigungen](GrumpyAnnouncements)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/announce create` | Server verwalten | Plant eine Ankündigung. Optionen: `channel` (Text- oder Ankündigungskanal, Pflicht), `in` (erste Sendung ab jetzt, z. B. `30m`, `2h`, `1d`, Pflicht), `message` (max. 1800 Zeichen, Pflicht), `recurring` (One-time only / Daily / Weekly / Monthly, Standard: einmalig), `ping-role` (optional). |
| `/announce list` | Server verwalten | Zeigt alle aktiven Ankündigungen mit ID, Kanal, nächstem Termin, Wiederholung und Textanfang (nur für dich sichtbar). |
| `/announce cancel` | Server verwalten | Bricht die Ankündigung mit der angegebenen `id` ab (Autovervollständigung schlägt aktive Ankündigungen vor). |

### [RSS](GrumpyRss)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/rss add` | Server verwalten | Abonniert einen Feed. Optionen: `url` (RSS/Atom, Pflicht), `channel` (Text- oder Ankündigungskanal, Standard: aktueller Kanal), `ping-role` (optional). Antwort enthält die Feed-ID. |
| `/rss remove` | Server verwalten | Entfernt das Abo mit der angegebenen `id` (siehe `/rss list`). |
| `/rss list` | Server verwalten | Listet alle Feeds des Servers mit ID, Kanal, URL und Ping-Rolle. |

### [YouTube](GrumpyYoutube)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/youtube add` | Server verwalten | Beobachtet einen Kanal. Optionen: `channel-id` (UC…, Pflicht; ein `youtube.com/channel/…`-Link geht auch), `channel` (Zielkanal, Standard: aktueller Kanal), `ping-role` (optional), `label` (Anzeigename, optional, max. 100 Zeichen). |
| `/youtube remove` | Server verwalten | Beendet die Beobachtung mit der angegebenen `id` (siehe `/youtube list`). |
| `/youtube list` | Server verwalten | Listet alle beobachteten Kanäle mit ID, Zielkanal, Anzeigename, Kanal-ID und Ping-Rolle. |

### [Twitch](GrumpyTwitch)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/twitch add` | Server verwalten | Beobachtet einen Streamer. Optionen: `login` (Twitch-Name, 3–25 Zeichen; ein `twitch.tv/…`-Link geht auch, Pflicht), `channel` (Zielkanal, Standard: aktueller Kanal), `ping-role` (optional). Fehlen die Zugangsdaten, wird trotzdem gespeichert und ein Hinweis angezeigt. |
| `/twitch remove` | Server verwalten | Beendet die Beobachtung mit der angegebenen `id` (siehe `/twitch list`). |
| `/twitch list` | Server verwalten | Listet alle Beobachtungen mit ID, Name, Zielkanal, Ping-Rolle; 🔴 = gerade live. |

### [Erinnerungen](GrumpyReminders)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/remind add` | Alle | Legt eine Erinnerung an. Optionen: `in` (Dauer, z. B. `30m`, `2h`, `1d12h`, Pflicht, max. 1 Jahr), `message` (Text, max. 500 Zeichen, Pflicht). Antwort (nur für dich) mit ID `R-…` und Zeitpunkt. |
| `/remind list` | Alle | Zeigt deine offenen Erinnerungen mit ID `R-…`, Zeitpunkt und Textanfang (nur für dich). |
| `/remind cancel` | Alle (nur eigene) | Löscht deine Erinnerung mit der angegebenen `id` (Zahl ohne `R-`). |

## Server-Werkzeuge

### [Einstellungen](GrumpySettings)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/settings addon module enabled` | Administrator | Schaltet `addons.<modul>` an oder aus (Autovervollständigung für den Modulnamen). **Wird erst nach einem Bot-Neustart wirksam.** |
| `/settings channel key channel` | Administrator | Setzt `channels.<key>` auf den gewählten Kanal. Wirkt **sofort**. |
| `/settings show` | Administrator | Zeigt alle Addon-Schalter mit 🟢/🔴. |

### [Eigene Befehle](GrumpyCommands)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/cmd name` | Alle (bzw. nur die erlaubte Rolle) | Führt einen eigenen Befehl aus. Die Autovervollständigung zeigt nur Befehle, die du benutzen darfst. |
| `/cc add name type response [description] [allowed-role]` | Server verwalten | Legt einen Befehl an. `type`: `text`, `embed` (JSON) oder `role-toggle` (dafür zusätzlich „Rollen verwalten“). |
| `/cc edit name [response] [description] [allowed-role] [clear-permissions]` | Server verwalten | Ändert Antwort, Beschreibung oder Rollen-Beschränkung. `clear-permissions:true` hebt die Beschränkung auf (nicht zusammen mit `allowed-role`). |
| `/cc delete name` | Server verwalten | Löscht den Befehl. |
| `/cc list` | Alle | Liste der Befehle. Rollen-beschränkte sieht nur, wer sie nutzen darf (Admins sehen alle). |
| `/cc info name` | Alle (mit gleicher Sichtbarkeitsregel) | Typ, Nutzungen, Ersteller, Beschreibung. |

### [Trigger](GrumpyTriggers)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/trigger add keyword match-type type response` | Server verwalten | Legt einen Trigger an. `match-type`: `contains` oder `exact`; `type`: `text` oder `embed` (JSON). |
| `/trigger remove keyword` | Server verwalten | Löscht den Trigger (Autovervollständigung). |
| `/trigger list` | Alle | Listet alle Trigger. |
| `/trigger info keyword` | Alle | Details: Stichwort, Vergleich, Art, Antwort, Nutzungen. |

### [Embed-Builder](GrumpyEmbed)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/embed build` | Server verwalten | Startet einen leeren Builder (verwirft einen älteren, nicht gesendeten Entwurf). |
| `/embed from-json json` | Server verwalten | Startet den Builder mit einem vorhandenen Embed-JSON (wird geprüft, bevor es übernommen wird). |

### [Rollen auf Zeit](GrumpyTempRoles)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/temprole add user role duration [reason]` | Rollen verwalten | Vergibt die Rolle für die angegebene Dauer. Läuft schon eine Temp-Zuweisung derselben Rolle, wird sie **verlängert** (neues Ende = jetzt + Dauer). |
| `/temprole list [user]` | Rollen verwalten | Laufende Temp-Rollen (bis zu 25), optional gefiltert auf ein Mitglied, mit Restlaufzeit. |
| `/temprole remove user role` | Rollen verwalten | Entzieht die Temp-Rolle sofort. |

### [Server-Statistik](GrumpyServerstats)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/serverstats add channel type [template]` | Server verwalten | Hängt einen Zähler an den Kanal und benennt ihn sofort um. `template` mit `{count}` als Zahl (max. 90 Zeichen). |
| `/serverstats remove channel` | Server verwalten | Löst den Zähler vom Kanal. Der Kanal bleibt bestehen und behält seinen letzten Namen. |
| `/serverstats list` | Server verwalten | Alle Zähler mit Kanal, Typ und Vorlage. |

## Minecraft

### [Minecraft](GrumpyMinecraft)

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/mc status` | Alle | Übersicht aller Server (Status, Spieler, Summe). Mit Option `server` die Detailansicht eines Servers: MOTD, Version, Ping, Adresse, Spielerliste und Server-Icon. Ergebnisse werden 10 Sekunden zwischengespeichert. |
| `/mc setup ankuendigungen` | Server verwalten | Setzt den Kanal (`kanal`) für Start-/Stopp-/Neustart-Meldungen. Grumpy prüft vorher, ob er dort Kanal sehen, Nachrichten senden und Links einbetten darf. |
| `/mc setup livestatus` | Server verwalten | Postet das Live-Status-Embed in `kanal` und hält es aktuell. Beim Umzug in einen anderen Kanal wird die alte Nachricht gelöscht. |
| `/mc setup aus` | Server verwalten | Schaltet mit `was` die **Ankündigungen** oder den **Live-Status** ab. Beim Live-Status wird die Status-Nachricht entfernt. |
