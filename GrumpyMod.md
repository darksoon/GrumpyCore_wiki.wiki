# Moderation (`mod`)

> 🇬🇧 [English version](GrumpyMod-EN)

Verwarnungen mit Fall-IDs, Kick, Bann, Tempbann, Timeout, automatische Eskalation, AutoMod, Anti-Nuke, Meldungen per `/report` und ein lückenloses Mod-Log – alles in einem Modul.

| | |
|---|---|
| Addon-Schalter | `addons.mod` in `config.yml` |
| Einstellungen | `configs/modules/mod.yml` (im Dashboard: Module → Moderation) |
| Dashboard | ja – Einstellungen unter **Module → Moderation**, Fälle und Mod-Aktionen unter **Verwalten → Fallhistorie** |
| Kanäle/Rollen aus config.yml | `channels.mod-log` (Mod-Log, Server-Audit, Nachrichten-Log), `channels.staff` (Meldungen), `channels.alert` + `roles.alert-ping` (Anti-Nuke), `roles.support` (Meldungs-Buttons) |

## Wofür

- **Manuelle Moderation:** `/mod warn`, `/mod kick`, `/mod ban`, `/mod tempban`, `/mod mute` usw. Jede Aktion bekommt eine Fall-ID (`P-123`) und landet im Mod-Log.
- **Eskalation:** Ab einer bestimmten Zahl aktiver Verwarnungen folgt automatisch Timeout, Kick oder Bann.
- **AutoMod:** Spam, Erwähnungs-Flut, Werbung/Einladungen, Phishing-Links (inkl. URLhaus), Großbuchstaben, Wiederholungen und ein Wortfilter.
- **Anti-Nuke:** erkennt Massen-Löschungen von Kanälen/Rollen und Massen-Banns, alarmiert das Team und entzieht dem Verursacher die Rollen.
- **Meldungen:** Mitglieder melden per `/report`, das Team reagiert mit Buttons direkt am Meldungs-Embed.
- **Protokolle:** Mod-Log, Server-Audit-Logger (Kanäle, Rollen, Mitglieder, Einladungen, Webhooks, Emojis) und Nachrichten-Log (Bearbeitungen und Löschungen mit Inhalt).

AutoMod, Anti-Nuke und die Protokolle arbeiten nur auf dem **Hauptserver** (`guildId` in `config.yml`).

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen:** `mod-log` setzen (Pflicht für alle Protokolle). Für Meldungen `staff`, für Anti-Nuke `alert` und optional die Rolle `alert-ping`. Rollen, die Meldungen bearbeiten dürfen, unter `support`.
2. **Module → Moderation:** AutoMod-Filter, Eskalation, Meldungen und Nachrichten-Log einstellen. Gespeichert wird sofort, ein Neustart ist nicht nötig.
3. **Verwalten → Fallhistorie:** Fälle eines Nutzers suchen, Verwarnungen aufheben und Mod-Aktionen (Verwarnen, Timeout, Kick, Bann, Tempbann) ausführen – mit denselben Rechte- und Hierarchie-Prüfungen wie die Slash-Befehle. Siehe [Mitglieder & Moderation](Dashboard-Members).

![Dialog „Moderationsaktion ausführen“ mit Timeout](images/dashboard/faelle-aktion.webp)

*Beispieldaten: Dialog „Moderationsaktion ausführen“ mit Timeout*

### Per Befehl

1. Kanäle mit `/settings channel` setzen (siehe [Einstellungen](GrumpySettings)) oder direkt in `config.yml`.
2. `configs/modules/mod.yml` bearbeiten und mit `/mod reload` neu einlesen.

## Befehle

Standard-Freigabe in Discord: **Mitglieder moderieren**. Einzelne Unterbefehle verlangen zusätzlich ein stärkeres Recht – das prüft Grumpy bei jeder Ausführung selbst, auch wenn in den Server-Integrationen etwas anderes eingestellt ist.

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

**Dauerangaben** (`duration`): `30m`, `2h`, `1d12h`, `90s` – Einheiten `s`, `m`, `h`, `d`. Eine reine Zahl zählt als Minuten.

**Rollenhierarchie:** Du kannst nur Mitglieder treffen, deren höchste Rolle unter deiner liegt (der Serverinhaber ist ausgenommen), und nur, wenn auch Grumpys Rolle über dem Ziel liegt. Dich selbst, Bots und den Inhaber kannst du nicht bestrafen.

### Meldungs-Buttons

Eine Meldung erscheint als Embed mit Buttons. Klicken dürfen Mitglieder mit **Mitglieder moderieren** oder einer Rolle aus `roles.support`. Für harte Aktionen braucht der Klickende zusätzlich das passende Recht:

| Button | Zusätzlich nötig | Wirkung |
|---|---|---|
| Ablehnen | – | Meldung als erledigt markieren |
| Verwarnen | – | Verwarnung (Eskalation nur bis zu deinen eigenen Rechten) |
| Timeout | Mitglieder moderieren | 10 Minuten Timeout |
| Kick | Mitglieder kicken | Kick |
| Bann | Mitglieder bannen | Bann |

### `/mod nuke` im Detail

- Nur in normalen Textkanälen. Geschützt sind Kanäle aus `config.yml` (`channels.*`), Community-Pflichtkanäle, der Meldungs-Kanal und Kanäle mit Panels, Tickets, Verlosungen o. Ä. in der Datenbank – dort verweigert Grumpy den Nuke.
- Du bestätigst per Button innerhalb von 30 Sekunden.
- Verweise auf den alten Kanal (Feeds, Erinnerungen, Watches …) werden auf den neuen Kanal umgehängt; das Mod-Log nennt dich als Auslöser.
- Nach dem Nuke postet Grumpy ein Embed, optional mit dem Bild aus `nuke.gifUrl`.

## Einstellungen

Datei `configs/modules/mod.yml`. Mögliche Werte für **Aktion** (`action`): `warn` (verwarnen), `delete` (nur löschen), `timeout`, `nothing` (nur protokollieren).

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Moderation aktiv – schaltet AutoMod ab, wenn `false` |
| `reportChannelId` | `"0"` | Report-Kanal. Reihenfolge für Meldungen: `channels.staff` → `reportChannelId` → `channels.mod-log` |
| `whitelistRoleIds` | `[]` | Ausgenommene Rollen – Mitglieder mit diesen Rollen prüft AutoMod nicht |
| `whitelistChannelIds` | `[]` | Ausgenommene Kanäle – hier greift AutoMod nicht (Threads erben vom Elternkanal) |
| `escalation[].threshold` | 3 / 5 / 7 | Ab Verwarnungen – ab so vielen **aktiven** Verwarnungen greift die Stufe |
| `escalation[].action` | `mute` / `kick` / `ban` | Strafe: `mute`, `kick` oder `ban` |
| `escalation[].durationMinutes` | `60` (bei `mute`) | **Timeout-Dauer (Minuten)** – nur für die Aktion `mute` (Timeout): 1–40320 (höchstens 28 Tage, Discord-Grenze). Bei `kick` und `ban` wird der Wert ignoriert – ein Eskalations-Bann ist immer dauerhaft. |
| `autoMod.antiSpam.enabled` | `true` | Spam-Schutz aktiv |
| `autoMod.antiSpam.messages` | `5` | Nachrichten – so viele Nachrichten im Zeitfenster lösen aus |
| `autoMod.antiSpam.windowSeconds` | `5` | Zeitfenster (Sekunden) |
| `autoMod.antiSpam.action` | `warn` | Aktion |
| `autoMod.antiSpam.timeoutMinutes` | `5` | Timeout (Minuten), wenn Aktion `timeout` |
| `autoMod.antiSpam.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.antiFlood.enabled` | `true` | Erwähnungs-Flut-Schutz aktiv |
| `autoMod.antiFlood.maxMentions` | `5` | Max. Erwähnungen pro Nachricht |
| `autoMod.antiFlood.action` | `warn` | Aktion |
| `autoMod.antiFlood.timeoutMinutes` | `10` | Timeout (Minuten) |
| `autoMod.antiFlood.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.antiAd.enabled` | `true` | Werbung & Einladungen aktiv |
| `autoMod.antiAd.blockInvites` | `true` | Discord-Einladungen blocken |
| `autoMod.antiAd.blockAllLinks` | `false` | Alle Links blocken (außer erlaubten Domains) |
| `autoMod.antiAd.allowedDomains` | `[]` | Erlaubte Domains, z. B. `youtube.com`, `twitch.tv` |
| `autoMod.antiAd.action` | `warn` | Aktion |
| `autoMod.antiAd.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.antiPhishing.enabled` | `true` | Anti-Phishing aktiv |
| `autoMod.antiPhishing.useBuiltinHeuristics` | `true` | Eingebaute Erkennung – nachgemachte Discord-/Steam-/Nitro-Domains und verdächtige Endungen mit Köder-Wörtern |
| `autoMod.antiPhishing.useUrlhaus` | `true` | URLhaus-Liste nutzen – öffentliche Liste aktiver Schadlinks (abuse.ch), stündlich aktualisiert, kein API-Key nötig |
| `autoMod.antiPhishing.customBlocklist` | `[]` | Eigene Sperrliste (Domains) – immer blocken |
| `autoMod.antiPhishing.allowlist` | `[]` | Erlaubte Domains – nie als Phishing werten (inkl. Subdomains). Offizielle Discord-/Steam-Domains sind schon eingebaut |
| `autoMod.antiPhishing.action` | `timeout` | Aktion |
| `autoMod.antiPhishing.timeoutMinutes` | `60` | Timeout (Minuten) |
| `autoMod.antiPhishing.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.antiCaps.enabled` | `true` | Großbuchstaben-Filter aktiv |
| `autoMod.antiCaps.threshold` | `0.7` | Anteil Großbuchstaben (0.1–1; 0.7 = ab 70 %) |
| `autoMod.antiCaps.minLength` | `10` | Ab Nachrichtenlänge (Zeichen) |
| `autoMod.antiCaps.action` | `delete` | Aktion |
| `autoMod.antiCaps.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.antiRepeat.enabled` | `true` | Wiederholungs-Filter aktiv |
| `autoMod.antiRepeat.repeats` | `3` | Gleiche Nachrichten im Zeitfenster |
| `autoMod.antiRepeat.windowSeconds` | `60` | Zeitfenster (Sekunden) |
| `autoMod.antiRepeat.action` | `warn` | Aktion |
| `autoMod.antiRepeat.deleteMessages` | `true` | Nachricht löschen |
| `autoMod.wordFilter.enabled` | `false` | Wortfilter aktiv |
| `autoMod.wordFilter.words` | `[]` | Gesperrte Wörter |
| `autoMod.wordFilter.substring` | `false` | Auch Wortteile – aus = nur ganze Wörter |
| `autoMod.wordFilter.action` | `warn` | Aktion |
| `autoMod.wordFilter.deleteMessages` | `true` | Nachricht löschen |
| `report.enabled` | `true` | `/report` aktiv |
| `report.cooldownSeconds` | `60` | **Wartezeit (Sekunden)** zwischen zwei Meldungen einer Person |
| `report.dailyLimit` | `10` | Meldungen pro Tag und Person (0 = unbegrenzt) |
| `messageLog.enabled` | `true` | Nachrichten-Log aktiv |
| `messageLog.logEdits` | `true` | Bearbeitungen protokollieren (alter und neuer Text) |
| `messageLog.logDeletes` | `true` | Löschungen protokollieren (mit Inhalt) |
| `messageLog.ignoreBots` | `true` | Bots ignorieren |
| `messageLog.ignoreChannelIds` | `[]` | Ignorierte Kanäle (Threads erben vom Elternkanal) |
| `messageLog.ignoreCategoryIds` | `[]` | Ignorierte Kategorien |
| `nuke.gifUrl` | `""` | GIF nach dem Nuke (URL) – leer = kein Bild |

Ohne eigene Eskalations-Einträge gilt die mitgelieferte Leiter: **3** aktive Verwarnungen → 60 min Timeout, **5** → Kick, **7** → Bann. Es greift immer die höchste passende Stufe.

### So arbeitet AutoMod

- Geprüft werden Text- und Ankündigungskanäle, Threads und Text-in-Voice. Bearbeitete Nachrichten werden erneut geprüft (ohne Spam-/Wiederholungszählung).
- Reihenfolge: Anti-Phishing zuerst, dann Werbung, Erwähnungs-Flut, Großbuchstaben, Wortfilter, Wiederholungen, Spam. Der erste Treffer entscheidet.
- AutoMod-Verwarnungen zählen zur Eskalation und werden ohne Obergrenze eskaliert; bei manuellen Verwarnungen wendet Grumpy höchstens die Stufe an, die der verwarnende Moderator selbst ausführen dürfte.
- Bots, ausgenommene Rollen und ausgenommene Kanäle werden nie geprüft.

### Anti-Nuke

Zählt pro Verursacher in einem 10-Sekunden-Fenster: **3** gelöschte Kanäle, **3** gelöschte Rollen oder **5** Banns. Wird ein Wert erreicht, schickt Grumpy einen Alarm in `channels.alert` (mit Ping auf `roles.alert-ping`) und entzieht dem Verursacher die Rollen (nicht beim Serverinhaber). Auch Banns und Nukes über Grumpys eigene Befehle zählen für den Moderator, der sie auslöst.

### Protokolle im Mod-Log

- **Mod-Log:** jede Mod-Aktion mit Fall-ID, Moderator und Grund.
- **Server-Audit:** Kanäle und Rollen (erstellt, geändert, gelöscht), Rollenänderungen an Mitgliedern, Kicks, Banns/Entbannungen, Nicknames, Namens- und Avatar-Wechsel, Einladungen, Webhooks und Emojis.
- **Nachrichten-Log:** bearbeitete und gelöschte Nachrichten mit Inhalt, auch Massenlöschungen. Der Mod-Log-Kanal selbst und Ticket-Kanäle werden nie protokolliert.

## Beispiele

### Szenario: Regelverstoß, der sich wiederholt

1. `/mod warn user:@Max reason:Spam im #allgemein` – Max bekommt Fall `P-41`, das Mod-Log zeigt den Eintrag.
2. Max macht weiter: nach der dritten aktiven Verwarnung greift die Eskalation automatisch (60 min Timeout).
3. `/mod history user:@Max` zeigt alle Fälle mit Status.
4. War eine Verwarnung falsch: `/mod unwarn id:41` – sie zählt nicht mehr zur Eskalation.

### Szenario: Beobachtung ohne Strafe

`/mod note user:@Max note:Wirkt wie Zweitaccount von @Moritz` – taucht in `/mod history` auf, Max bekommt nichts mit.

### Szenario: Spam-Welle aufräumen

- Nur ein Nutzer: `/mod purge scan:200 user:@Spammer`
- Nur Links/Text: `/mod purge scan:100 contains:discord.gg`
- Kanal komplett leeren (auch Nachrichten älter als 14 Tage): `/mod nuke` und bestätigen.
- Danach vorübergehend bremsen: `/mod slowmode seconds:30`.

### Szenario: Zeitlich begrenzter Bann

`/mod tempban user:@Troll duration:3d reason:Beleidigungen` – nach drei Tagen entbannt Grumpy automatisch (Prüfung jede Minute). Ein späterer Dauerbann über `/mod ban` hebt den Tempban auf, damit keine automatische Entbannung mehr folgt.

### Szenario: Meldung bearbeiten

1. Ein Mitglied nutzt `/report user:@X reason:Beleidigt im Voice proof:<Screenshot>`.
2. Im Team-Kanal erscheint das Meldungs-Embed. Ein Supporter klickt **Verwarnen**, ein Moderator bei Bedarf **Timeout**.
3. Die Buttons werden danach deaktiviert und zeigen, wer was gemacht hat.

### Szenario: Fallhistorie auswerten

`/mod modlog-search moderator:@Anna type:ban days:30` zeigt Annas Banns der letzten 30 Tage; `/mod modlog-export type:warn days:90` liefert eine CSV für die Auswertung.

## Häufige Probleme

**„Hierarchie“-Fehler bei `/mod kick`/`ban`** – Deine höchste Rolle oder die von Grumpy liegt nicht über der Rolle des Ziels. Grumpys Rolle in den Servereinstellungen nach oben schieben.

**„Dir fehlt das Recht …“ obwohl der Befehl sichtbar ist** – Sichtbar ist `/mod` für alle mit „Mitglieder moderieren“. Kick, Bann, Nuke, Clear/Purge und Reload prüfen zusätzliche Rechte (siehe Tabelle).

**Eskalation greift nicht** – Nur aktive Verwarnungen zählen; aufgehobene (`/mod unwarn`) und Notizen nicht. Bei manuellen Verwarnungen wird eine Stufe übersprungen, die dein eigenes Recht übersteigt (z. B. Bann ohne „Mitglieder bannen“).

**AutoMod reagiert nicht** – Nur auf dem Hauptserver aktiv. Prüfe `enabled`, den jeweiligen Filter, ausgenommene Rollen/Kanäle und ob Grumpy im Kanal Nachrichten verwalten darf.

**Legitimer Link wird als Phishing gelöscht** – Domain unter `autoMod.antiPhishing.allowlist` eintragen.

**`/mod clear` löscht nicht alles** – Discord erlaubt Sammel-Löschung nur für Nachrichten unter 14 Tagen. Für ältere: `/mod nuke`.

**`/mod nuke` wird verweigert** – Der Kanal ist geschützt (in `config.yml` hinterlegt, Community-Kanal, Report-Kanal oder mit Panels/Tickets verknüpft). Das ist Absicht.

**Meldungen kommen nicht an** – Weder `channels.staff` noch `reportChannelId` noch `channels.mod-log` ist gesetzt bzw. Grumpy darf dort nicht schreiben.

**Nichts im Mod-Log** – `channels.mod-log` fehlt oder Grumpy hat dort keine Schreibrechte. Für den Server-Audit braucht Grumpy außerdem „Audit-Log anzeigen“.

## Siehe auch

- [Willkommen & Verifizierung](GrumpyWelcome) – Raid-Schutz und CAPTCHA
- [Rollen auf Zeit](GrumpyTempRoles)
- [Rechtemodell](Permissions) · [Schutzfunktionen](Security)
- [Mitglieder & Moderation im Dashboard](Dashboard-Members)
