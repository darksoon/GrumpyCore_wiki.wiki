# Einstellungen (`settings`)

> 🇬🇧 [English version](GrumpySettings-EN)

Der Befehl `/settings` ändert die zentrale `configs/config.yml` direkt aus Discord: Module an- und ausschalten und die zentralen Kanal-IDs setzen. Dasselbe geht im Dashboard unter **Module** und **Kanäle & Rollen**.

| | |
|---|---|
| Addon-Schalter | `addons.settings` in `config.yml` |
| Einstellungen | keine eigene YAML – schreibt in `configs/config.yml` (`addons.*`, `channels.*`) |
| Dashboard | ja – **Module** (Schalter) und **Kanäle & Rollen**, beide nur im Hauptserver |
| Kanäle/Rollen aus config.yml | alle `channels.*` |

## Wofür

- Schnell ein Modul abschalten, ohne die Datei per SFTP zu bearbeiten.
- Kanäle setzen oder umziehen, ohne den Bot neu zu starten.
- Überblick, welche Module gerade aktiv sind.

Grumpy schreibt die Datei **kommentarerhaltend** und atomar (erst in eine Temp-Datei, dann umbenennen) – ein Absturz mitten im Schreiben hinterlässt keine kaputte `config.yml`.

## Einrichten

### Im Dashboard

- **Module**: Kacheln mit An/Aus-Schalter für jedes Modul. Hinweis im Dashboard: „Änderungen an den Schaltern werden nach einem Bot-Neustart wirksam.“
- **Kanäle & Rollen**: alle `channels.*` und `roles.*` als Auswahlfelder.

Beide Seiten sind **global** (eine `config.yml` für den ganzen Bot) und deshalb nur sichtbar, wenn du im Dashboard den **Hauptserver** (`guildId`) gewählt hast. Details: [Dashboard: Einstellungen](Dashboard-Settings).

### Per Befehl

Einfach `/settings …` im Hauptserver ausführen – es ist nichts vorzubereiten.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/settings addon module enabled` | Administrator | Schaltet `addons.<modul>` an oder aus (Autovervollständigung für den Modulnamen). **Wird erst nach einem Bot-Neustart wirksam.** |
| `/settings channel key channel` | Administrator | Setzt `channels.<key>` auf den gewählten Kanal. Wirkt **sofort**. |
| `/settings show` | Administrator | Zeigt alle Addon-Schalter mit 🟢/🔴. |

**Kanal-Keys für `/settings channel`:** `welcome`, `verify`, `mod-log`, `alert`, `staff`, `support`, `ticket-log`, `news`, `voice-lobby`, `help`, `radio`, `suggestions`, `starboard`, `levelup`.

- `voice-lobby` und `radio` verlangen einen **Sprachkanal**, alle anderen einen Text- oder Ankündigungskanal.
- Bei `help`, `verify` und `support` erinnert Grumpy daran, das Panel neu zu posten: `/help redeploy`, `/welcome setup-verify` bzw. `/tickets setup-panel`.

**Modul-Keys für `/settings addon`:** `welcome`, `mod`, `tickets`, `news`, `voice`, `help`, `customcmd`, `music`, `reactionroles`, `leveling`, `suggestions`, `polls`, `starboard`, `reminders`, `birthdays`, `rss`, `giveaways`, `serverstats`, `announcements`, `events`, `settings`, `youtube`, `twitch`, `triggers`, `invites`, `embed`, `temproles`, `minecraft`.

## Einstellungen

Das Modul hat keine eigene YAML. Es bearbeitet diese Blöcke in `configs/config.yml` (vollständige Referenz: [Konfiguration](Configuration)):

| Key | Standard | Bedeutung |
|---|---|---|
| `addons.<modul>` | `true` | Modul geladen (Befehle, Listener, Hintergrundläufe). `false` = beim Start komplett übersprungen |
| `channels.<key>` | `""` | Zentrale Kanal-ID für den jeweiligen Zweck |

Rollen (`roles.*`) setzt du im Dashboard unter **Kanäle & Rollen** oder direkt in der Datei – dafür gibt es keinen Unterbefehl.

## Warum ein Neustart bei Addon-Schaltern?

Beim Start lädt Grumpy nur die Module, deren Schalter an ist; abgeschaltete Module werden gar nicht registriert, ihre Hintergrundläufe nicht gestartet. Ein Schalter, der zur Laufzeit umgelegt wird, landet deshalb nur in der Datei und wirkt beim nächsten Start. `/settings addon` und das Dashboard weisen darauf hin. Kanal-IDs dagegen liest Grumpy bei jeder Verwendung frisch – sie wirken sofort.

## Beispiele

### Szenario: Starboard vorübergehend abschalten

1. `/settings addon module:starboard enabled:false`
2. Bot neu starten (Pelican: „Restart“).
3. `/settings show` zeigt `🔴 starboard`; die `/starboard`-Befehle sind verschwunden.

### Szenario: Neuen Support-Kanal verwenden

1. `/settings channel key:support channel:#support-neu`
2. `/tickets setup-panel panel-id:support` – postet das Panel (sofern das Panel keinen eigenen Kanal in `tickets.yml` hat).

## Häufige Probleme

**Modul bleibt nach `/settings addon` aktiv bzw. inaktiv** – Neustart fehlt. Addon-Schalter wirken erst beim nächsten Start.

**„Falscher Kanaltyp“** – `voice-lobby` und `radio` brauchen einen Sprachkanal, alle anderen Keys einen Textkanal.

**„config.yml konnte nicht geschrieben werden“** – Dateirechte im Container prüfen (der Bot muss `configs/` beschreiben dürfen) und ob die Datei gültiges YAML ist.

**Befehl `/settings` nicht sichtbar** – Er ist nur für Mitglieder mit Administrator-Recht vorgesehen.

## Siehe auch

- [Konfiguration](Configuration)
- [Dashboard: Einstellungen](Dashboard-Settings)
- [Rechtemodell](Permissions)
