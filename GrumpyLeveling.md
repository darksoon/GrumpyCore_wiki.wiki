# Level & XP (`leveling`)

> 🇬🇧 [English version](GrumpyLeveling-EN)

Mitglieder sammeln XP für Nachrichten und Zeit im Sprachkanal, steigen im Level auf und bekommen automatisch Belohnungsrollen. Rang-Karte, Ranglisten (gesamt, Woche, Monat) und zeitlich begrenzte XP-Boosts sind eingebaut.

| | |
|---|---|
| Addon-Schalter | `addons.leveling` in `config.yml` |
| Einstellungen | `configs/modules/leveling.yml` (im Dashboard: Module → Level & XP) |
| Dashboard | ja – Mitglieder & Moderation → Level & XP (Rangliste, XP anpassen, XP-Boost, Belohnungsrollen) |
| Kanäle/Rollen aus config.yml | `channels.levelup` (Fallback für den Level-Up-Kanal) |

## Wofür

- **Aktivität belohnen:** Wer schreibt oder im Sprachkanal redet, steigt im Level auf.
- **Rollen automatisch vergeben:** z. B. „Stammgast“ ab Level 10.
- **Wettbewerb:** Wochen- und Monatsranglisten mit Saison-Abschluss.
- **Aktionen:** „Doppel-XP-Wochenende“ per `/xp boost`.

XP werden nur auf dem Hauptserver (`guildId` aus `config.yml`) vergeben.

### So werden XP berechnet

- **Nachrichten:** Pro Nachricht eine Zufallsmenge zwischen `messageXp.min` und `messageXp.max` (Standard 15–25). Danach gilt ein Cooldown pro Person (Standard 60 Sekunden) – Spam bringt also nichts. Bots bekommen keine XP.
- **Sprachkanal:** Jede Minute gibt es `voiceXp.xpPerMinute` XP (Standard 2). Voraussetzung: nicht vom Server stummgeschaltet/taub, nicht selbst taub gestellt, und – solange `voiceXp.soloAllowed` aus ist – mindestens zwei Nicht-Bots im Kanal (Anti-AFK).
- **Level-Formel** (MEE6-kompatibel): Von Level *n* auf *n+1* brauchst du `5·n² + 50·n + 100` XP. Level 1 = 100 XP, Level 2 = 255 XP insgesamt, Level 5 = 1.075 XP insgesamt.
- **Multiplikatoren** werden miteinander multipliziert: Kanal-Multiplikator × Rollen-Multiplikator × aktiver XP-Boost.
  - **Kanal:** exakter Treffer auf den Kanal; `0` bedeutet „hier gibt es nie XP“, egal welcher Boost läuft.
  - **Rolle:** Hat jemand mehrere Rollen mit Multiplikator, zählt nur der **höchste** (kein Aufaddieren).
  - **Boost:** serverweiter Faktor aus `/xp boost`, bis er abläuft.

### Level-Up

Beim Aufstieg postet Grumpy den Text aus `levelUp.message` plus eine Level-Up-Karte (Bild). Wohin:

1. `levelUp.channel` aus `leveling.yml`, sonst
2. `channels.levelup` aus `config.yml`, sonst
3. im Kanal, in dem die Nachricht geschrieben wurde.

Der Wert `dm` schickt die Meldung stattdessen per Direktnachricht.

## Einrichten

### Im Dashboard

1. **Module → Level & XP** öffnen (nur auf dem Hauptserver bearbeitbar, die Einstellungen gelten global).
2. XP-Bereich, Cooldown, Voice-XP und Level-Up-Text einstellen. Die Rang-Karte siehst du dort direkt als Vorschau mit deiner Akzentfarbe.
3. Unter **Mitglieder & Moderation → Level & XP** Belohnungsrollen pflegen, XP einzelner Mitglieder anpassen oder einen XP-Boost starten. XP **geben** oder **setzen** auf dein eigenes Konto geht dort nicht (außer als Serverinhaber) – das muss jemand anderes tun, sonst könntest du dir selbst Belohnungsrollen verschaffen.

![Einstellungs-Editor „Level & XP“ mit Rang-Karten-Vorschau und Hilfetexten](images/dashboard/einstellungen-leveling.webp)

*Beispieldaten: Einstellungs-Editor „Level & XP“ mit Rang-Karten-Vorschau und Hilfetexten*

### Per Befehl

1. `configs/modules/leveling.yml` bearbeiten (wird beim ersten Start mit Standardwerten angelegt).
2. Bot neu starten oder die Einstellungen im Dashboard speichern – Änderungen im Dashboard wirken sofort.
3. Mit `/rank` prüfen, ob XP ankommen.

> **Wichtig für Belohnungsrollen:** Grumpy braucht „Rollen verwalten“, und seine höchste Rolle muss **über** allen Belohnungsrollen liegen.

## Befehle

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

Dauerangaben: `30m`, `2h`, `1d` usw.

## Einstellungen

Datei: `configs/modules/leveling.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Leveling aktiv. Aus = keine XP, `/xp` antwortet mit „deaktiviert“. |
| `messageXp.enabled` | `true` | XP für Nachrichten vergeben. |
| `messageXp.min` | `15` | XP pro Nachricht (min.). 1–1000, muss ≤ Maximum sein. |
| `messageXp.max` | `25` | XP pro Nachricht (max.). 1–1000. |
| `messageXp.cooldownSeconds` | `60` | **Wartezeit (Sekunden)** zwischen zwei XP-Nachrichten pro Person. 0–3600. |
| `messageXp.ignoredChannels` | `[]` | Kanäle ohne XP für Nachrichten. |
| `voiceXp.enabled` | `true` | XP für Zeit im Sprachkanal. |
| `voiceXp.xpPerMinute` | `2` | **XP pro Minute im Sprachkanal**. 0 schaltet Voice-XP praktisch ab. Keine XP gibt es bei Server-Stumm/-Taub oder selbst taub geschaltet; nur selbst stumm geschaltet zählt weiter. |
| `voiceXp.excludedChannels` | `[]` | Ausgenommene Sprachkanäle (z. B. AFK-Kanal). |
| `voiceXp.soloAllowed` | `false` | Auch allein im Kanal XP bekommen. Aus = mindestens zwei Nicht-Bots nötig. |
| `levelUp.channel` | `""` | Kanal für Level-Ups. Leer = `channels.levelup` bzw. Kanal der Nachricht, `dm` = per Direktnachricht, sonst eine Kanal-ID. |
| `levelUp.message` | `🎉 {user} hat **Level {level}** erreicht!` | Level-Up-Text, max. 500 Zeichen. Platzhalter: `{user}`, `{level}`, `{xp}`. |
| `roleRewards[].level` | – | Level, ab dem die Belohnungsrolle vergeben wird. |
| `roleRewards[].roleId` | – | Die Belohnungsrolle. |
| `stackRoles` | `true` | **Rollen stapeln**. An = frühere Belohnungsrollen bleiben beim Aufstieg erhalten. Aus = man hat immer nur die höchste verdiente, niedrigere werden entfernt. |
| `roleMultipliers[].roleId` | – | Rolle mit XP-Multiplikator (z. B. Server-Booster). |
| `roleMultipliers[].multiplier` | – | Faktor 0–10 (1 = normal, 2 = doppelt). Bei mehreren Rollen zählt der höchste. |
| `channelMultipliers[].channelId` | – | Kanal mit eigenem Multiplikator. |
| `channelMultipliers[].multiplier` | – | Faktor 0–10. `0` = in diesem Kanal nie XP. |
| `accentColor` | `#5865F2` | Farbe der Rank-Karte (XP-Balken), Format `#RRGGBB`. |

## Beispiele

### Szenario: Belohnungsrollen für Stammgäste

```yaml
roleRewards:
  - level: 5
    roleId: "111111111111111111"   # „Neuling+“
  - level: 20
    roleId: "222222222222222222"   # „Stammgast“
stackRoles: false
```

Mit `stackRoles: false` hat jemand auf Level 20 nur noch „Stammgast“, „Neuling+“ wird entfernt.

### Szenario: Doppel-XP-Wochenende

```
/xp boost multiplier:2 duration:2d
```

Grumpy kündigt den Boost öffentlich an. Mit `/xp boost-status` siehst du die Restlaufzeit, mit `/xp boost-stop` beendest du ihn früher.

### Szenario: Spam-Kanal ohne XP, Support-Kanal mit Bonus

```yaml
channelMultipliers:
  - channelId: "333333333333333333"   # #memes
    multiplier: 0
  - channelId: "444444444444444444"   # #hilfe
    multiplier: 1.5
```

### Szenario: Monatsrangliste abschließen

Am Monatsende `/xp season-reset timeframe:Monat` ausführen: Grumpy postet die Top 10 mit Medaillen und startet die Monatswertung neu.

## Häufige Probleme

**Belohnungsrolle wird nicht vergeben** – Grumpy fehlt „Rollen verwalten“, oder die Rolle liegt über Grumpys höchster Rolle. Rolle in den Servereinstellungen unter Grumpys Rolle ziehen. Außerdem vergibt Grumpy vor jeder Vergabe keine Rolle, die inzwischen Team-Rechte hat oder Dashboard-Zugriff gibt, und keine von einer Integration verwaltete Rolle.

**Im Dashboard lässt sich eine Belohnungsrolle nicht hinzufügen** – Neue Belohnungsrollen müssen unter deiner eigenen höchsten Rolle liegen. Rollen mit Team-Rechten (z. B. Administrator, Bannen, Rollen verwalten) dürfen nur Administratoren eintragen. Außerdem gelten Belohnungsrollen global und sind nur auf dem Hauptserver änderbar.

**Keine Voice-XP** – Allein im Kanal gibt es nur mit `voiceXp.soloAllowed: true` XP. Selbst-taub oder server-stumm zählt nicht. Prüfe auch `voiceXp.excludedChannels` und Kanal-Multiplikatoren mit `0`.

**Level-Up-Meldungen landen im falschen Kanal** – Reihenfolge beachten: `levelUp.channel` schlägt `channels.levelup`. Beide leer = Kanal der Nachricht.

**`/xp boost` meldet ungültige Dauer** – Format wie `30m`, `2h`, `1d` verwenden.

## Siehe auch

- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Selbst wählbare Rollen](GrumpyReactionRoles)
- [Konfiguration](Configuration)
- [Befehlsübersicht](Command-Reference)
