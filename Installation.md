# Installation & Deployment

## Voraussetzungen
- Pelican Panel mit Node.js Egg
- Discord Bot Token ([Developer Portal](https://discord.com/developers/applications))
- Bot mit: **Presence Intent**, **Server Members Intent**, **Message Content Intent**

---

## Schritt 1 — Discord Bot erstellen

1. [discord.com/developers/applications](https://discord.com/developers/applications) → **New Application**
2. Links auf **Bot** → **Add Bot**
3. **Public Bot** deaktivieren
4. Alle drei Intents aktivieren
5. **Token** kopieren

---

## Schritt 2 — Pelican Panel

**Egg:** `egg-grumpy-core-nodejs.json` (im GrumpyCore Repo)

```
Docker Image:  ghcr.io/goover/bots:nodemongo8
Startup:       npm install --omit=dev && node index.js
RAM:           512 MB empfohlen
```

---

## Schritt 3 — Dateien hochladen

```
build/        ← kompilierter Code (MUSS dabei sein!)
index.js      ← Root-Einstiegspunkt
package.json
```

> `configs/` und `database.sqlite` NICHT hochladen — werden automatisch erstellt.

---

## Schritt 4 — Ersten Start

1. Bot starten
2. Konsole zeigt fehlende IDs:
```
[WARN] [Startup] channels.welcome is not set in configs/config.yml
```
3. `configs/config.yml` befüllen → [[Configuration]]
4. `reload` in der Pelican-Konsole

---

## Shell-Commands

| Command | Funktion |
|---|---|
| `reload` | Alle Addons & Configs neu laden |
| `reload GrumpyMod` | Einzelnes Addon neu laden |
| `addons` | Geladene Addons anzeigen |
| `stop` | Bot sauber herunterfahren |
| `help` | Alle Commands |

---

## Bot einladen

```
https://discord.com/api/oauth2/authorize?client_id=BOT_ID&permissions=8&scope=applications.commands%20bot
```
`BOT_ID` = Application-ID aus dem Developer Portal
