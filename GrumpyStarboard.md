# Sternwand (`starboard`)

> 🇬🇧 [English version](GrumpyStarboard-EN)

Nachrichten, die genug ⭐-Reaktionen sammeln, landen automatisch als Kopie auf der Sternwand – einem eigenen Kanal mit den Highlights deines Servers.

| | |
|---|---|
| Addon-Schalter | `addons.starboard` in `config.yml` |
| Einstellungen | `configs/modules/starboard.yml` (im Dashboard: Module → Sternwand) |
| Dashboard | ja – Mitglieder & Moderation → Sternwand (Rangliste, Statistik, Einträge entfernen) |
| Kanäle/Rollen aus config.yml | `channels.starboard` (Fallback, wenn `channelId` leer ist) |

## Wofür

- Erreicht eine Nachricht die eingestellte Zahl an Reaktionen mit dem Sternwand-Emoji, postet Grumpy sie auf die Sternwand (mit Link zum Original und Zähler).
- Der Zähler wird live aktualisiert. Fällt er unter die Schwelle oder wird das Original gelöscht, verschwindet der Eintrag wieder.
- **Datenschutz eingebaut:** Aus Kanälen, die `@everyone` nicht sehen kann, wird nichts auf eine öffentliche Sternwand kopiert, und aus NSFW-Kanälen nichts auf eine Nicht-NSFW-Sternwand.
- Sterne von Bots und (standardmäßig) der eigene Stern des Autors zählen nicht.

## Einrichten

### Im Dashboard

1. Hauptserver wählen → **Module → Sternwand**.
2. **Starboard-Kanal** wählen (oder leer lassen und unter **Kanäle & Rollen** den Kanal `starboard` setzen).
3. **Benötigte Reaktionen** und ggf. Emoji anpassen, speichern.

![Sternwand mit Statistik und Einträgen](images/dashboard/sternwand.webp)

*Beispieldaten: Sternwand mit Statistik und Einträgen*

Unter **Mitglieder & Moderation → Sternwand** siehst du die meistgesternten Nachrichten (Zeitraum: Gesamt, 30 Tage, 7 Tage), Einträge, Sterne und Top-Autor. Mit „Nachrichten verwalten“ kannst du dort einen Eintrag dauerhaft entfernen.

### Per Befehl

1. Kanal in `configs/modules/starboard.yml` → `channelId` eintragen oder mit `/settings channel` den Kanal `starboard` setzen.
2. Grumpy braucht im Sternwand-Kanal „Nachrichten senden“, „Links einbetten“ und „Nachrichtenverlauf anzeigen“, in den Quellkanälen „Nachrichtenverlauf anzeigen“.

## Befehle

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/starboard top [timeframe] [limit]` | Alle | Meistgesternte Nachrichten. `timeframe`: Gesamt (`all`) oder dieser Monat (`month`, letzte 30 Tage). `limit` 1–25, Standard 10. |
| `/starboard stats [user]` | Alle | Statistik des Servers (Einträge, Sterne) oder eines Mitglieds (Einträge, Sterne gesamt, bester Eintrag). |
| `/starboard remove message-id` | „Nachrichten verwalten“ | Nimmt eine Nachricht dauerhaft aus der Sternwand. Anzugeben ist die ID der **Original**-Nachricht, nicht die des Sternwand-Posts. Neue Sterne posten sie nicht erneut. |

## Einstellungen

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | **Starboard aktiv**. |
| `channelId` | `""` | **Starboard-Kanal**. Leer = `channels.starboard` aus `config.yml`. Ohne Kanal ist die Sternwand inaktiv. |
| `emoji` | `⭐` | **Emoji**, das als Stern zählt (Unicode-Emoji). |
| `threshold` | `3` | **Benötigte Reaktionen** (1–100), ab denen eine Nachricht auf die Sternwand kommt. |
| `ignoredChannels` | `[]` | **Ignorierte Kanäle** – Nachrichten von dort kommen nie auf die Sternwand. |
| `ignoreBots` | `true` | **Bots ignorieren** – Nachrichten von Bots und Sterne von Bots zählen nicht. |
| `selfStarAllowed` | `false` | **Eigene Sterne zählen** – an = wer seine eigene Nachricht mit einem Stern markiert, zählt mit; aus = der Stern des Autors auf seiner eigenen Nachricht wird nicht mitgezählt. |

Pro Eintrag speichert Grumpy Originalkanal, Original-Nachricht, Sternwand-Post, Anzahl Sterne und Autor.

## Beispiele

### Szenario: Meme-Kanal-Highlights

Du willst nur die besten Memes hervorheben, aber keine Bot-Posts und nichts aus dem Team-Kanal.

- `threshold: 5`
- `ignoredChannels`: Team-Kanal eintragen
- `ignoreBots: true`

Bekommt ein Meme 5 ⭐, erscheint es auf der Sternwand. Fällt es auf 4, wird der Post wieder entfernt.

### Szenario: Unpassenden Eintrag entfernen

Jemand hat eine unpassende Nachricht hochgesternt. Kopiere die ID der Original-Nachricht und nutze `/starboard remove message-id:<ID>` – oder im Dashboard unter **Sternwand** den Eintrag entfernen. Der Eintrag bleibt gesperrt.

## Häufige Probleme

**Nichts erscheint auf der Sternwand** – Kein Kanal gesetzt (`channelId` und `channels.starboard` leer), der Quellkanal ist in `ignoredChannels`, oder der Autor hat sich selbst gesternt (zählt nicht).

**Nachricht aus einem privaten Kanal kommt nicht auf die Sternwand** – Absicht: Inhalte aus nicht öffentlichen Kanälen werden nicht auf eine öffentliche Sternwand kopiert (gleiches gilt für NSFW).

**Anderes Emoji zählt nicht** – Nur das in `emoji` eingestellte Emoji wird gezählt.

## Siehe auch

- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Konfiguration](Configuration)
