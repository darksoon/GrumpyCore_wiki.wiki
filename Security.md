# Schutzfunktionen

> 🇬🇧 [English version](Security-EN)

Was Grumpy für die Sicherheit deines Servers – und seiner selbst – tut. Wer was darf, steht im [Rechtemodell](Permissions).

## Auf einen Blick

| Schutz | Wogegen | Wo einstellen |
|---|---|---|
| Anti-Phishing | Fake-Nitro, gefälschte Discord-/Steam-Seiten, bekannte Schadlinks | [Moderation](GrumpyMod) → `autoMod.antiPhishing` |
| AutoMod | Spam, Erwähnungs-Flut, Werbung, Caps, Wiederholungen, Wortfilter | [Moderation](GrumpyMod) → `autoMod` |
| Anti-Nuke | Massen-Löschen von Kanälen/Rollen, Massen-Banns | fest eingebaut, Alarm in `channels.alert` |
| Verifizierung & CAPTCHA | Bots und Wegwerf-Konten | [Willkommen & Verifizierung](GrumpyWelcome) |
| Raid-Schutz | Beitrittswellen | [Willkommen & Verifizierung](GrumpyWelcome) → `verification.protection.raid` |
| Rollen-Sicherheit | Rechteausweitung über selbst vergebbare Rollen | fest eingebaut, siehe [Rechtemodell](Permissions) |
| Mention-Schutz | ungewollte `@everyone`-/Rollen-Pings | fest eingebaut |
| Schutz ausgehender Abrufe | Zugriffe auf interne Netze über Feed-/Bild-/Stream-URLs | fest eingebaut |
| Dashboard-Grundschutz | fremde Zugriffe, Session-Diebstahl, Cross-Site-Anfragen | fest eingebaut |
| Gateway-Watchdog | „Zombie“-Bot, der nicht mehr reagiert | fest eingebaut |

## Anti-Phishing

- **Eingebaute Erkennung:** erkennt Domains, die sich als Discord, Steam oder Nitro ausgeben, sowie verdächtige Domain-Endungen in Kombination mit typischen Köder-Wörtern („free nitro“ & Co.).
- **URLhaus:** gleicht Links mit der öffentlichen Liste aktiver Schadlinks von abuse.ch ab. Die Liste wird stündlich lokal aktualisiert, ein API-Key ist nicht nötig.
- **Eigene Listen:** `customBlocklist` wird immer geblockt, `allowlist` nie als Phishing gewertet. Offizielle Discord- und Steam-Domains sind bereits freigegeben.
- Anti-Phishing läuft **vor** allen anderen AutoMod-Filtern und prüft auch **nachträglich bearbeitete** Nachrichten – ein harmloser Text, der später zum Phishing-Link wird, fällt also ebenfalls auf.
- Standard-Reaktion: Nachricht löschen und 60 Minuten Timeout.

## Anti-Nuke

Grumpy liest das Discord-Audit-Log mit und zählt pro Verursacher innerhalb von 10 Sekunden gelöschte Kanäle (ab 3), gelöschte Rollen (ab 3) und Banns (ab 5). Bei Überschreitung:

1. Alarm in `channels.alert`, optional mit Ping auf `roles.alert-ping`.
2. Dem Verursacher werden die Rollen entzogen (außer dem Serverinhaber).

Auch Banns und Kanal-Nukes, die über Grumpys eigene Befehle laufen, zählen für den auslösenden Moderator – ein kompromittiertes Team-Konto kann den Schutz also nicht über den Bot umgehen.

## Verifizierung, CAPTCHA und Raid-Schutz

- Neue Mitglieder sehen bis zur Verifizierung nur den Verify-Kanal (Rolle `unverified`, Kanalrechte richtest du ein).
- Vor dem CAPTCHA prüft Grumpy Kontoalter, Profilbild und gesperrte Namensmuster.
- Das CAPTCHA kommt per DM als Rechenaufgabe oder verzerrtes Bild; nach zu vielen Fehlversuchen folgt Kick, Bann oder nichts (einstellbar).
- Bei einer Beitrittswelle geht der Server in einen Lockdown: Verifizieren ist gesperrt, Neuzugänge können automatisch gekickt oder gebannt werden.

Details: [Willkommen & Verifizierung](GrumpyWelcome).

## Rollen-Sicherheit

- Bei selbst wählbaren Rollen, Rollen auf Zeit und Rollen-Befehlen prüft Grumpy Hierarchie und gefährliche Rechte, bevor eine Rolle vergeben werden kann. Rollen mit Rechten wie Administrator, Bannen oder Nachrichten verwalten kann nur ein Administrator einrichten.
- Sticky Roles geben nie Rollen mit gefährlichen Rechten zurück und nichts nach einem Bann.
- Mod-Aktionen respektieren die Rollenhierarchie; die automatische Eskalation geht nur bis zu den Rechten des verwarnenden Moderators.

Details: [Rechtemodell](Permissions).

## Mention-Schutz

- Begrüßungen, Mod-Log, Server-Audit und viele andere Bot-Nachrichten lösen keine `@everyone`-, `@here`- oder Rollen-Pings aus, auch wenn der Text sie enthält.
- Wer beim Einrichten einer Ankündigung oder eines Feeds eine Ping-Rolle wählt, muss diese Rolle selbst pingen dürfen – für `@everyone`, `@here` und nicht erwähnbare Rollen braucht es „@everyone, @here und alle Rollen erwähnen“.

## Schutz ausgehender Abrufe

Wenn Grumpy Adressen abruft, die jemand eingetragen hat – RSS-Feeds, Radio-Streams, Bildvorschauen im Dashboard –, gilt:

- Nur **öffentliche** Adressen. Lokale, private und reservierte Netze (z. B. `127.0.0.1`, `10.x`, `192.168.x`, Link-Local) werden abgelehnt.
- Die geprüfte IP wird für die Verbindung festgehalten, damit ein DNS-Trick zwischen Prüfung und Abruf nicht greift.
- Jede Weiterleitung wird erneut geprüft; die Zahl der Weiterleitungen und die Größe der Antwort sind begrenzt.

## Dashboard-Grundschutz

- **Login nur über Discord** (OAuth2, nur `identify` und `guilds`, mit `state`-Prüfung). Grumpy speichert kein Discord-Token.
- **Sitzung:** zufällige Session-ID in einem signierten `httpOnly`-Cookie (`SameSite=Lax`, bei HTTPS `Secure`), gültig 7 Tage, gespeichert in der Datenbank. Abmelden beendet die Sitzung serverseitig.
- **Rechte bei jeder Anfrage frisch:** Zugriff und Bereichsrechte werden bei jedem Aufruf gegen Discord geprüft, nicht aus der Sitzung übernommen.
- **Schutz vor Cross-Site-Anfragen:** Änderungen brauchen einen eigenen Header und eine passende Herkunft (`Origin`).
- **Rate-Limits** auf Login und API, dazu Sicherheits-Header (Content-Security-Policy, Einbetten in fremde Seiten verboten, `nosniff`).
- **Geheimnisse bleiben geheim:** Felder wie API-Schlüssel, Secrets und Tokens liefert das Dashboard nur maskiert aus. Beim Speichern bleibt der alte Wert erhalten, solange du keinen neuen eingibst.
- **Transkripte** werden in einem abgeschotteten Rahmen (Sandbox) angezeigt.
- **Globale Einstellungen** (Module, Kanäle & Rollen, Dashboard-Zugriff) lassen sich nur über den Hauptserver ändern.
- **Protokoll:** Jede Änderung landet im Dashboard-Audit und als Embed im Mod-Log. Siehe [Audit-Log](Dashboard-Audit-Log).

Betreibe das Dashboard hinter einem Reverse-Proxy mit TLS und gib den Port nicht direkt ins Internet frei. Mehr unter [Dashboard](Dashboard) und [Konfiguration](Configuration).

## Weitere Schutzmechanismen

- **Gateway-Watchdog:** Bekommt Grumpy fünf Minuten lang keine Verbindung zu Discord, beendet er sich mit einer Meldung an den Fehler-Webhook (`errorWebhook`), und Pelican/Docker startet ihn neu. Bei endgültigen Fehlern (z. B. ungültiges Token, fehlende Intents) beendet er sich sofort statt im Leerlauf zu hängen.
- **Robuste Einstellungen:** Ein Tippfehler in einer Modul-YAML setzt nur das betroffene Feld auf den Standard zurück, nicht das ganze Modul.
- **CSV-Export:** `/mod modlog-export` entschärft Inhalte, die Tabellenprogramme als Formel ausführen würden.
- **Geschützte Kanäle bei `/mod nuke`:** zentrale Kanäle und Kanäle mit Panels, Tickets oder Verlosungen lassen sich nicht nuken.

## Tipps für einen sicheren Betrieb

- Bot-Token und Dashboard-Secrets lieber als Umgebungsvariablen setzen (`DISCORD_TOKEN`, `DASHBOARD_CLIENT_SECRET` …) statt in `config.yml` – siehe [Konfiguration](Configuration).
- Grumpys Rolle hoch genug, aber gib ihm nur die Rechte, die deine Module brauchen.
- Dashboard-Rollenregeln aktivieren, wenn nicht jeder mit „Server verwalten“ alles im Panel ändern soll.
- Updates zeitnah einspielen – siehe [Update & Deploy](Update-and-Deploy).
- Sicherheitsprobleme bitte nicht öffentlich posten, sondern direkt an den Entwickler (darksoon) melden.

## Siehe auch

- [Rechtemodell](Permissions)
- [Moderation](GrumpyMod) · [Willkommen & Verifizierung](GrumpyWelcome)
- [Dashboard](Dashboard)
