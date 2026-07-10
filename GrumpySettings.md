# Settings — zentrale Config-Verwaltung

`/settings` ist der zentrale Command zum Umschalten von Addons und Setzen von Channel-IDs, **ohne** die `config.yml` von Hand zu bearbeiten. Änderungen werden atomar in `configs/config.yml` geschrieben (Write auf Temp-Datei + Rename, kein Risiko einer korrupten Config bei Absturz mitten im Schreiben).

> Es gibt für dieses Modul **keine** eigene `configs/modules/settings.yml` — `/settings` ist ein reiner Command, der direkt die `config.yml` patcht. Es gibt keine Zod-Schema-Datei zu dokumentieren.

---

## Aktivierung

`/settings` ist ein Core-Command und immer verfügbar — kein `addons.*`-Eintrag nötig.

**Berechtigung:** Standardmäßig `Administrator` (per `setDefaultMemberPermissions`). Server-Admins können das in den Discord-Integrations-Einstellungen pro Rolle/Kanal überschreiben.

---

## Wichtig: Addon vs. Channel — unterschiedliches Verhalten

| Subcommand | Wirkung | Neustart nötig? |
|---|---|---|
| `/settings addon` | Schreibt `addons.<key>` in `config.yml` | **Ja** — Module werden nur beim Bot-Start geladen/entladen, ein Toggle zur Laufzeit lädt das Modul nicht nach |
| `/settings channel` | Schreibt `channels.<key>` in `config.yml` | **Nein** — wirkt sofort, da Module Channel-IDs live aus dem In-Memory-Config lesen |

Der Bot weist bei `/settings addon` explizit per Warnhinweis in der Antwort darauf hin, dass ein Neustart nötig ist.

---

## Commands

### `/settings addon <module> <enabled>`

Aktiviert/deaktiviert ein Modul in `config.yml` unter `addons.<module>`.

- `module`: String mit Autocomplete, muss einer der gültigen Addon-Keys sein (siehe Liste unten)
- `enabled`: `true`/`false`

```
/settings addon module:leveling enabled:true
/settings addon module:polls enabled:false
```

Ungültige Keys werden abgelehnt (Schutz davor, dass ein Tippfehler einen beliebigen neuen `addons.*`-Key in die `config.yml` schreibt).

**Gültige Addon-Keys:**

```
welcome, mod, tickets, news, voice, help, customcmd, music,
reactionroles, leveling, suggestions, polls, starboard,
reminders, birthdays, rss, giveaways, serverstats,
announcements, events, triggers
```

> ⚠️ **Ein Bot-Neustart ist erforderlich**, damit die Änderung greift. Der Bot bestätigt den Toggle sofort, aktualisiert aber nur den In-Memory-Wert (relevant für ein sofortiges `/settings show` im selben Prozess) — die eigentliche Modul-Registrierung passiert ausschließlich beim Boot.

---

### `/settings channel <key> <channel>`

Setzt eine vom Bot verwendete Channel-ID unter `channels.<key>` in `config.yml`.

- `key`: Auswahl aus fester Liste (siehe unten)
- `channel`: Text-, Ankündigungs- oder Voice-Channel — je nach `key` wird zur Laufzeit geprüft, ob der Typ passt

```
/settings channel key:mod-log channel:#mod-log
/settings channel key:voice-lobby channel:🔊-Lobby
```

**Gültige Channel-Keys:**

```
welcome, verify, mod-log, alert, staff, support, ticket-log,
news, voice-lobby, help, radio, suggestions, starboard, levelup
```

Davon sind **`voice-lobby`** und **`radio`** Voice-only — hier wird ein Text-/Ankündigungskanal abgelehnt. Alle übrigen Keys erwarten Text oder Ankündigung — hier wird ein Voice-Channel abgelehnt.

> Wirkt **sofort**, kein Neustart nötig.

---

### `/settings show`

Zeigt den aktuellen Aktivierungsstatus aller Addon-Keys als Liste (🟢 aktiv / 🔴 inaktiv), ephemeral.

```
/settings show
```

---

## Referenz: Antworttexte

| Situation | Antwort |
|---|---|
| Addon-Toggle erfolgreich | ✅ Modul `<module>` ist jetzt **aktiviert/deaktiviert**. ⚠️ Neustart-Hinweis |
| Unbekanntes Modul | ❌ Unbekanntes Modul: `<module>` |
| Channel-Set erfolgreich | ✅ `<key>` gesetzt auf `<channel>` — sofort wirksam |
| Falscher Channel-Typ (braucht Voice) | ❌ `<key>` muss ein Voice-Channel sein |
| Falscher Channel-Typ (braucht Text) | ❌ `<key>` muss ein Text- oder Ankündigungskanal sein |
| Schreibfehler | ❌ Konnte config.yml nicht schreiben: `<error>` |

---

## Besonderheiten

- Alle Antworten sind **ephemeral** (nur für den ausführenden Admin sichtbar).
- `/settings addon` und `/settings channel` schreiben direkt in die Live-`config.yml` unter `CONFIG_DIR` (Standard: `configs/`) — mittels `parseDocument`/`setIn` aus der `yaml`-Bibliothek, sodass bestehende Kommentare und Formatierung der Datei erhalten bleiben.
- Schlägt das Schreiben fehl (z.B. Datei nicht lesbar, ungültiges YAML), wird der Fehler ephemeral zurückgemeldet und **nichts** geändert.
- Die Liste der gültigen Addon-Keys ist manuell synchron zum `AddonsSchema` in `#lib/config.js` zu halten — bei neuen Modulen muss `ADDON_KEYS` im Command-Code erweitert werden, sonst lässt sich das neue Modul nicht per `/settings addon` togglen.
