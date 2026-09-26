# Server-Statistik (`serverstats`)

> 🇬🇧 [English version](GrumpyServerstats-EN)

Live-Zähler als Kanalname: Grumpy benennt einen Sprach- oder Textkanal regelmäßig um, z. B. in „👥 Members: 1234“ oder „🎮 Minecraft: 17 online“.

| | |
|---|---|
| Addon-Schalter | `addons.serverstats` in `config.yml` |
| Einstellungen | keine YAML – Zähler liegen in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Server-Zähler |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

Zahlen, die jeder in der Kanalliste sieht, ohne dass jemand einen Befehl tippen muss – Mitglieder, Menschen ohne Bots, Bots, Boosts oder Minecraft-Spieler über alle Server.

## Einrichten

Tipp: Lege eine eigene Kategorie „📊 Statistik“ mit gesperrten Sprachkanälen an (niemand darf beitreten). Grumpy braucht dort „Kanäle verwalten“.

### Im Dashboard

**Inhalte & Automationen → Server-Zähler → Zähler anhängen**: „Sprach- oder Textkanal“ wählen, „Was wird gezählt?“ auswählen und optional die Vorlage anpassen. Vorlagen lassen sich später ändern; Änderungen greifen beim nächsten Durchlauf.

![Server-Zähler für Mitglieder und Minecraft-Spieler](images/dashboard/zaehler.webp)

*Beispieldaten: Server-Zähler für Mitglieder und Minecraft-Spieler*

Zähler benennen Kanäle um. Deshalb brauchst du zum Anhängen, Ändern und Entfernen im Dashboard selbst „Kanäle verwalten“ (beim Anhängen auch im gewählten Kanal), zusätzlich zum Bereich **Zähler: Bearbeiten**. Fehlt es, erscheint „Zähler benennen Kanäle um — dafür brauchst du „Kanäle verwalten“.“

### Per Befehl

```
/serverstats add channel:#stats-1 type:Members (total)
```

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/serverstats add channel type [template]` | Server verwalten | Hängt einen Zähler an den Kanal und benennt ihn sofort um. `template` mit `{count}` als Zahl (max. 90 Zeichen). |
| `/serverstats remove channel` | Server verwalten | Löst den Zähler vom Kanal. Der Kanal bleibt bestehen und behält seinen letzten Namen. |
| `/serverstats list` | Server verwalten | Alle Zähler mit Kanal, Typ und Vorlage. |

## Einstellungen

Keine YAML. Pro Zähler speichert Grumpy: Kanal, Typ, Vorlage und den zuletzt geschriebenen Wert.

### Zählertypen

| Typ | Auswahl im Befehl | Im Dashboard | Standard-Vorlage |
|---|---|---|---|
| `members` | Members (total) | Mitglieder gesamt | `👥 Members: {count}` |
| `humans` | Humans (non-bot) | Menschen (ohne Bots) | `🙋 Humans: {count}` |
| `bots` | Bots | Bots | `🤖 Bots: {count}` |
| `boosts` | Server boosts | Server-Boosts | `💎 Boosts: {count}` |
| `mc_players` | Minecraft players (all servers) | Minecraft-Spieler (alle Server) | `🎮 Minecraft: {count} online` |

| Regel | Wert |
|---|---|
| Aktualisierung | alle 10 Minuten (Discord erlaubt nur 2 Umbenennungen pro Kanal in 10 Minuten) |
| Umbenennung | nur wenn sich der Wert geändert hat |
| Max. Zähler pro Server | 10 |
| Kanaltypen | Sprach- oder Textkanal |
| Gelöschter Kanal | Zähler wird automatisch entfernt |

`mc_players` ist die Summe der Spieler aller online erreichbaren Server aus dem [Minecraft-Modul](GrumpyMinecraft). Ist das Modul aus oder hat es noch nicht abgefragt, steht dort `0`.

## Beispiele

### Szenario: Statistik-Kategorie

```
/serverstats add channel:🔊stats-1 type:Members (total)
/serverstats add channel:🔊stats-2 type:Server boosts template:💜 Boosts: {count}
/serverstats add channel:🔊stats-3 type:Minecraft players (all servers)
```

### Szenario: Deutsche Beschriftung

`/serverstats add channel:#zähler type:Humans (non-bot) template:🙋 Mitglieder: {count}`

## Häufige Probleme

**Kanalname ändert sich nicht** – Grumpy fehlt „Kanäle verwalten“ auf dem Kanal, oder der Wert hat sich seit dem letzten Durchlauf nicht geändert. Bis zu 10 Minuten warten.

**Zahl bei „Humans“/„Bots“ bleibt stehen** – Diese Typen brauchen die vollständige Mitgliederliste; ist sie gerade nicht vollständig geladen, überspringt Grumpy die Aktualisierung und versucht es beim nächsten Durchlauf.

**Minecraft-Zähler zeigt 0** – [Minecraft-Modul](GrumpyMinecraft) aus, keine Server eingetragen oder alle offline.

**„Zähler nicht gefunden“ bei `remove`** – An diesem Kanal hängt kein Zähler; mit `/serverstats list` prüfen.

## Siehe auch

- [Minecraft](GrumpyMinecraft)
- [Dashboard: Inhalte & Automationen](Dashboard-Content)
