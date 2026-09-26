# Willkommen & Verifizierung (`welcome`)

> 🇬🇧 [English version](GrumpyWelcome-EN)

Begrüßt neue Mitglieder mit Banner oder Embed, verabschiedet sie, schützt den Server mit Verifizierung, CAPTCHA und Raid-Schutz, kündigt Boosts an und gibt Rückkehrern ihre Rollen zurück (Sticky Roles).

| | |
|---|---|
| Addon-Schalter | `addons.welcome` in `config.yml` |
| Einstellungen | `configs/modules/welcome.yml` (im Dashboard: Module → Willkommen, mit Live-Vorschau für Embeds und Banner) |
| Dashboard | ja – Module → Willkommen |
| Kanäle/Rollen aus config.yml | `channels.welcome` (Begrüßung, Abschied, Boosts), `channels.verify` (Verifizierungs-Panel), `roles.unverified`, `roles.member` |

## Wofür

- **Begrüßung:** ein gerendertes Banner-Bild mit Avatar oder ein Embed, optional mit Begleittext (z. B. mit Erwähnung).
- **Abschied:** zufälliger Text, Embed oder Banner, wenn jemand geht.
- **Verifizierung:** Neue Mitglieder bekommen die Rolle `roles.unverified`, klicken im Verify-Kanal auf den Button und lösen per DM ein CAPTCHA (Mathe-Aufgabe oder Bild). Danach wird `roles.unverified` entfernt und `roles.member` vergeben.
- **Schutz vor dem Start der Verifizierung:** Mindestalter des Kontos, Profilbild-Pflicht, gesperrte Namensmuster.
- **Raid-Schutz:** Kommen zu viele Mitglieder in kurzer Zeit, sperrt Grumpy die Verifizierung für eine Weile (Lockdown) und kann Neuzugänge währenddessen kicken oder bannen.
- **Boost-Ankündigung:** eine Nachricht, sobald jemand den Server boostet.
- **Sticky Roles:** Wer geht und innerhalb der Frist zurückkommt, bekommt seine Rollen wieder.

Alle Funktionen arbeiten nur auf dem **Hauptserver** (`guildId`).

## Einrichten

### Im Dashboard

1. **Kanäle & Rollen:** `welcome` und `verify` als Kanäle, `unverified` und `member` als Rollen setzen. Diese beiden Rollen bekommt jeder Neuzugang automatisch – deshalb prüft das Dashboard sie wie eine direkte Vergabe durch dich (unter deiner höchsten Rolle, keine Team-Rechte, keine Rolle mit Dashboard-Zugriff).
2. **Module → Willkommen:** Begrüßungsart, Texte, Farben und Verifizierung einstellen. Embeds zeigen eine Discord-ähnliche Vorschau, Banner eine echte Bildvorschau mit den noch nicht gespeicherten Werten.
3. Das Verifizierungs-Panel postet Grumpy beim nächsten Start automatisch in `channels.verify`, wenn noch keines existiert. Sofort geht es mit `/welcome setup-verify`.

![Embed-Gruppe der Begrüßung mit Live-Vorschau](images/dashboard/einstellungen-welcome-embed.webp)

*Beispieldaten: Embed-Gruppe der Begrüßung mit Live-Vorschau*

### Per Befehl

1. Kanäle und Rollen mit `/settings channel` bzw. in `config.yml` eintragen (siehe [Einstellungen](GrumpySettings)).
2. `/welcome setup-verify` postet das Panel.
3. Einzelne Funktionen schaltest du mit `/welcome toggle` an und aus, den Verifizierungs-Log setzt du mit `/welcome set-channel`. Nach Änderungen an der YAML: `/welcome reload`.

**Wichtig für die Rechte:** Grumpys Rolle muss **über** `unverified`, `member` und allen Sticky-Rollen stehen, und Grumpy braucht „Rollen verwalten“. Richte die Kanalrechte so ein, dass `unverified` nur den Verify-Kanal sieht.

## Befehle

Standard-Freigabe in Discord: **Server verwalten**. Die `preview`-Befehle sind nur für dich sichtbar (ephemeral) und brauchen keine zusätzliche Prüfung; alle anderen prüft Grumpy bei jeder Ausführung erneut auf „Server verwalten“.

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

## Einstellungen

Datei `configs/modules/welcome.yml`. Standardwerte = die Vorlage, die Grumpy beim ersten Start anlegt.

| Key | Standard | Bedeutung |
|---|---|---|
| `join.enabled` | `true` | Begrüßung aktiv |
| `join.mode` | `banner` | Begrüßungsart: `banner` (Bild) oder `embed` |
| `join.contentMessage` | `%user_mention% Willkommen auf **%guild_name%**!` | **Begleittext** – normaler Text über Embed/Banner; nur hier pingt eine Erwähnung (`%user_mention%`) wirklich. Platzhalter siehe unten |
| `join.embed` | Titel „Welcome to %guild_name%!“ … | Embed: Titel, Beschreibung, Farbe, Bilder, Autor, Footer, Felder, Zeitstempel – siehe [Konfiguration](Configuration#embed-felder) |
| `join.banner.backgroundColor` | `#1a1a2e` | Banner-Hintergrund |
| `join.banner.accentColor` | `#ff6b35` | Banner-Akzent |
| `join.banner.textColor` | `#ffffff` | Banner-Textfarbe |
| `join.banner.backgroundUrl` | `""` | Banner-Hintergrundbild (URL): direkter `https://`-Link auf ein öffentliches Bild (PNG/JPG/WebP, max. 4 MB und 4096 × 4096 Pixel, empfohlen 1024 × 450). Leer = einfarbiger Hintergrund |
| `join.banner.label` | `· WELCOME ·` | Banner-Überschrift |
| `leave.enabled` | `true` | Abschied aktiv |
| `leave.mode` | `banner` | Abschiedsart: `text`, `embed` oder `banner` |
| `leave.messages` | drei Texte | Abschiedstexte – einer wird zufällig gewählt (im Modus `text` allein, sonst als Begleittext). `%user_name%` setzt den Namen ein; Erwähnungen gehen ins Leere, die Person ist ja weg |
| `leave.embed` | Titel „Auf Wiedersehen 👋“ … | Embed (Modus `embed`) – siehe [Konfiguration](Configuration#embed-felder) |
| `leave.banner.backgroundColor` | `#2a1a1a` | Banner-Hintergrund |
| `leave.banner.accentColor` | `#ed4245` | Banner-Akzent |
| `leave.banner.textColor` | `#ffffff` | Banner-Textfarbe |
| `leave.banner.backgroundUrl` | `""` | Banner-Hintergrundbild (URL), gleiche Regeln wie beim Begrüßungsbanner |
| `leave.banner.label` | `· GOODBYE ·` | Banner-Überschrift |
| `leave.banner.subText` | `Auf Wiedersehen!` | Banner-Untertitel |
| `verification.enabled` | `true` | Verifizierung aktiv |
| `verification.logChannelId` | `"0"` | Verifizierungs-Log – Kanal für alle Verifizierungs-Ereignisse (`0` = aus) |
| `verification.captcha.type` | `image` | CAPTCHA-Art: `math` (Rechenaufgabe) oder `image` (verzerrtes Bild) |
| `verification.captcha.timeoutSeconds` | `300` | Zeit zum Lösen (Sekunden), 30–3600 |
| `verification.captcha.maxAttempts` | `3` | Versuche, 1–10 |
| `verification.captcha.sessionCooldownSeconds` | `60` | Wartezeit nach Fehlschlag (Sekunden) |
| `verification.protection.minAccountAgeDays` | `7` | Mindestalter des Kontos (Tage); `0` = aus |
| `verification.protection.requireAvatar` | `false` | Profilbild verlangen |
| `verification.protection.blockedUsernamePatterns` | `[]` | **Gesperrte Namensmuster** als Platzhalter-Muster (keine regulären Ausdrücke): `*` = beliebig viele Zeichen, `?` = genau eines, Groß-/Kleinschreibung egal. Ohne Platzhalter gilt „Name enthält den Text“. |
| `verification.protection.raid.enabled` | `true` | Raid-Schutz aktiv |
| `verification.protection.raid.joinThreshold` | `5` | Beitritte bis Alarm |
| `verification.protection.raid.windowSeconds` | `30` | Zeitfenster (Sekunden) |
| `verification.protection.raid.lockdownSeconds` | `600` | Sperrdauer (Sekunden) |
| `verification.protection.raid.onJoinDuringLockdown` | `nothing` | Beitritt während Sperre: `nothing`, `kick` oder `ban` |
| `verification.panel.embed` | Titel „✅ Verifizierung“ … | Embed des Verifizierungs-Panels – siehe [Konfiguration](Configuration#embed-felder) |
| `verification.panel.buttonLabel` | `Regeln akzeptieren & Verifizieren` | Button-Text |
| `verification.panel.buttonStyle` | `Primary` | Button-Farbe: `Primary`, `Secondary`, `Success`, `Danger` |
| `verification.panel.buttonEmoji` | `📜` | Button-Emoji |
| `verification.failAction` | `kick` | Bei Fehlschlag (alle Versuche verbraucht): `kick`, `ban` oder `nothing` |
| `boost.enabled` | `true` | Boost-Ankündigung aktiv (Kanal: `channels.welcome`) |
| `boost.embed` | Titel „💜 Neuer Boost!“ … | Embed der Boost-Ankündigung – siehe [Konfiguration](Configuration#embed-felder) |
| `stickyRoles.enabled` | `true` | Sticky Roles aktiv |
| `stickyRoles.maxAgeDays` | `30` | Merken für (Tage) – so lange bleiben Rollen nach dem Verlassen gespeichert |

### Platzhalter

In Texten und Embeds ersetzt Grumpy: `%user%`, `%user_name%`, `%user_tag%` (Benutzername), `%user_mention%` (Erwähnung), `%user_id%`, `%user_avatar%`, `%user_created_date%`, `%member_joined_date%`, `%member_nickname%`, `%guild_name%`, `%guild_id%`, `%guild_icon%`, `%guild_members%`, `%guild_owner_id%`, `%guild_created_date%`, `%now_date%`, `%now_relative%`.

Begrüßungen erwähnen nur Nutzer – `@everyone`, `@here` und Rollen werden nie ausgelöst, auch wenn sie im Text stehen.

### Ablauf der Verifizierung

1. Beitritt: Raid-Zähler läuft mit. Im Lockdown greift ggf. `onJoinDuringLockdown`.
2. Sticky Roles werden zurückgegeben (falls vorhanden). Wer dabei `roles.member` zurückbekommt, erhält kein `unverified`.
3. Sonst vergibt Grumpy `roles.unverified` und postet die Begrüßung.
4. Klick auf den Button: Während eines Lockdowns wird abgewiesen. Dann prüft Grumpy Kontoalter, Profilbild und Namensmuster – wer durchfällt, bekommt einen Hinweis, wird aber nicht bestraft.
5. CAPTCHA per DM. Richtig → `unverified` weg, `member` dazu. Alle Versuche falsch → `failAction`.

Jeder Schritt landet im Verifizierungs-Log, sofern gesetzt.

### Sticky Roles

- Grumpy merkt sich die Rollen beim Verlassen und gibt sie bei Rückkehr innerhalb von `maxAgeDays` zurück.
- Nie zurückgegeben werden: Rollen über Grumpy, von Integrationen verwaltete Rollen und Rollen mit gefährlichen Rechten (Administrator, Server/Rollen/Kanäle/Webhooks/Nachrichten verwalten, Bannen, Kicken, Moderieren, @everyone erwähnen).
- [Rollen auf Zeit](GrumpyTempRoles), die in der Zwischenzeit abgelaufen sind, kommen nicht zurück.
- Ein Bann löscht die gespeicherten Rollen – nach einer Entbannung startet das Mitglied von vorn.

## Beispiele

### Szenario: Bild-Begrüßung einrichten

1. Dashboard → Module → Willkommen: `join.mode` auf `banner`, Farben und `join.banner.label` anpassen, Vorschau prüfen, speichern.
2. `/welcome preview` zeigt dir das Ergebnis mit deinem Avatar.

### Szenario: Schutz gegen Bot-Wellen

- `verification.protection.minAccountAgeDays: 14`, `requireAvatar: true`
- `blockedUsernamePatterns: ["*free*nitro*", "discord?gift*"]` (Platzhalter-Muster, keine Regex)
- Raid-Schutz: `joinThreshold: 8`, `windowSeconds: 20`, `onJoinDuringLockdown: kick`
- Ist der Angriff vorbei: `/welcome clear-lockdown`.

### Szenario: Mitglied hängt in der Verifizierung

Hat jemand keine DMs erlaubt oder alle Versuche verbraucht: erst `/welcome reset user:@Name` (neuer Versuch ohne Wartezeit). Wenn es trotzdem nicht klappt: `/welcome force-verify user:@Name`.

### Szenario: Verifizierung vorübergehend abschalten

`/welcome toggle feature:verification enabled:false` – neue Mitglieder bekommen dann kein `unverified` mehr. Zurück mit `enabled:true`.

## Häufige Probleme

**Neue Mitglieder bekommen keine `unverified`-Rolle** – Grumpys Rolle steht unter `unverified` oder ihm fehlt „Rollen verwalten“. Grumpy meldet das einmalig im Verifizierungs-Log.

**`unverified`/`member` wird nie vergeben, Log sagt „NOT assigned: dangerous“** – Die Rolle hat inzwischen Team-Rechte (z. B. Kanäle verwalten, Bannen) oder gibt Dashboard-Zugriff. Grumpy prüft das vor jeder automatischen Vergabe und verteilt solche Rollen nie an Neuzugänge. Rechte der Rolle reduzieren oder eine andere Rolle eintragen.

**CAPTCHA kommt nicht an** – Das Mitglied hat DMs von Servermitgliedern deaktiviert. Grumpy sagt das beim Klick auf den Button; Lösung: DMs erlauben oder `/welcome force-verify`.

**Button meldet „Raid-Schutz-Modus“** – Ein Raid-Lockdown läuft. Warten (`lockdownSeconds`) oder `/welcome clear-lockdown`.

**Banner zeigt Kästchen statt Zeichen** – Auf minimalen Hosts fehlen Schriftarten für Sonderzeichen. Nur einfache Zeichen in `label`/`subText` verwenden.

**Hintergrundbild erscheint nicht** – `backgroundUrl` muss ein direkter `https://`-Link auf ein öffentlich erreichbares Bild sein, höchstens 4 MB und 4096 × 4096 Pixel. `http://`, interne Adressen und zu große Bilder werden ignoriert – im Banner wie in der Dashboard-Vorschau.

**Namensmuster greift nicht mehr** – Seit 2.1.1 sind `blockedUsernamePatterns` Platzhalter-Muster (`*`, `?`), keine regulären Ausdrücke. Alte Regex-Muster wie `^free.?nitro` werden wörtlich verglichen; im Log steht beim Start ein Hinweis. Umschreiben, z. B. zu `free*nitro*`.

**Kein Verify-Panel im Kanal** – `channels.verify` fehlt oder `verification.enabled` ist aus. Mit `/welcome setup-verify` neu posten.

**Rückkehrer bekommt eine Rolle nicht zurück** – Die Rolle hat gefährliche Rechte, liegt über Grumpy oder die Frist `stickyRoles.maxAgeDays` ist abgelaufen.

## Siehe auch

- [Moderation](GrumpyMod) – AutoMod, Anti-Nuke
- [Schutzfunktionen](Security)
- [Konfiguration](Configuration) – `channels`, `roles`, Embed-Felder
- [Einstellungs-Editor im Dashboard](Dashboard-Settings)
