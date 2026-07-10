# Serverstats — Live-Zähler-Kanäle

GrumpyServerstats hängt Live-Zähler an Voice- oder Text-Kanäle: Der Kanalname wird automatisch mit einer Zahl aktualisiert (z. B. „👥 Members: 1234"). Es gibt **keine "online"-Zähler-Option** — das würde den privilegierten `GuildPresences`-Intent voraussetzen, den der Bot bewusst nicht anfordert. Verfügbar sind stattdessen: Gesamt-Mitglieder, Menschen (ohne Bots), Bots und Server-Boosts.

---

## Aktivierung

In `configs/config.yml`:

```yaml
addons:
  serverstats: true   # Standard: true
```

Es gibt keine eigene `configs/modules/serverstats.yml` — das Modul ist rein datenbankbasiert. Zähler werden ausschließlich über den `/serverstats`-Command angelegt/entfernt, nicht über eine Konfigurationsdatei.

---

## Zähler-Typen

| Typ | Bedeutung | Standard-Template |
|---|---|---|
| `members` | Alle Mitglieder (`guild.memberCount`) | `👥 Members: {count}` |
| `humans` | Mitglieder ohne Bots | `🙋 Humans: {count}` |
| `bots` | Nur Bot-Accounts | `🤖 Bots: {count}` |
| `boosts` | Aktive Server-Boosts | `💎 Boosts: {count}` |

> **Kein Online-Zähler:** Um zu wissen, wer gerade online/idle/dnd ist, bräuchte der Bot den privilegierten Presence-Intent (`GuildPresences`) — dieser wird aus Datenschutz-/Skalierungsgründen bewusst nicht angefordert. Es lässt sich daher nur zwischen Mitgliedern und Bots unterscheiden, nicht nach Online-Status.

Das Template kann pro Zähler individuell angepasst werden (Platzhalter `{count}`, max. 90 Zeichen, der fertige Kanalname wird auf 100 Zeichen gekürzt).

---

## Aktualisierungs-Intervall

Der Bot prüft und aktualisiert **alle 10 Minuten** alle konfigurierten Zähler serverübergreifend. Dieses Intervall ist bewusst gewählt: Discord limitiert Kanal-Umbenennungen auf **2 pro 10 Minuten pro Kanal** — bei genau diesem Takt kann der Bot also jeden Tick sicher versuchen umzubenennen, ohne das Rate-Limit zu reißen.

- Hat sich der Wert seit dem letzten Tick nicht geändert, wird der Rename-API-Call komplett übersprungen.
- Beim `/serverstats add` wird sofort ein erster Umbenennungs-Versuch unternommen, damit man nicht bis zu 10 Minuten auf das erste sichtbare Ergebnis warten muss.
- Wird ein verknüpfter Kanal gelöscht, entfernt der Bot den zugehörigen Zähler beim nächsten Tick automatisch aus der Datenbank.
- Maximal **10 Zähler pro Server** sind gleichzeitig erlaubt.

---

## Commands

### `/serverstats add`

Hängt einen Live-Zähler an einen Kanal.

| Option | Pflicht | Beschreibung |
|---|---|---|
| `channel` | ✅ | Voice- oder Text-Kanal, dessen Name überschrieben wird |
| `type` | ✅ | `members` \| `humans` \| `bots` \| `boosts` |
| `template` | ❌ | Eigener Namens-Template mit `{count}` (max. 90 Zeichen) — sonst Standard-Template |

```
/serverstats add channel:#mitglieder-count type:members
/serverstats add channel:🔊-boosts type:boosts template:"💎 Boosts: {count}"
```

Ein Kanal kann nur **einen** Zähler haben. Schlägt der Umbenennungs-Versuch direkt nach dem Anlegen fehl (z. B. Rate-Limit), wird der Zähler trotzdem gespeichert und beim nächsten 10-Minuten-Tick automatisch nachgeholt.

---

### `/serverstats remove`

Entfernt den Zähler von einem Kanal (der Kanalname selbst bleibt wie zuletzt gesetzt).

| Option | Pflicht | Beschreibung |
|---|---|---|
| `channel` | ✅ | Kanal, dessen Zähler entfernt werden soll |

```
/serverstats remove channel:#mitglieder-count
```

---

### `/serverstats list`

Listet alle konfigurierten Zähler des Servers mit Kanal, Typ und Template.

```
/serverstats list
```

---

## Berechtigungen

- **Command-Nutzung:** `Server verwalten` (Manage Guild) — als Discord-Default-Berechtigung gesetzt, vom Server-Admin über Integrationen anpassbar.
- **Bot-Berechtigung:** Der Bot benötigt `Kanäle verwalten` (Manage Channels), um Kanalnamen umzubenennen.
