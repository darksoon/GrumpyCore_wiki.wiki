# Installation & Deployment

## Voraussetzungen
- Pelican Panel mit Node.js Egg
- Discord Bot Token ([Developer Portal](https://discord.com/developers/applications))
- Bot mit: **Presence Intent**, **Server Members Intent**, **Message Content Intent**
- PostgreSQL-Datenbank (Prisma 7) — Verbindungs-URL wird als `DATABASE_URL` Env-Variable gesetzt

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
Docker Image:  ghcr.io/goover/bots:node20
Startup:       npm install --omit=dev && npx prisma migrate deploy && node index.js
RAM:           512 MB empfohlen
```

**Umgebungsvariablen im Pelican Panel:**

| Variable | Beschreibung |
|---|---|
| `DATABASE_URL` | PostgreSQL-Verbindungs-URL, z.B. `postgresql://user:pass@host:5432/grumpy` |

---

## Schritt 3 — Dateien hochladen

```
src/          ← Sapphire-Quellcode (Listener, Commands, Modules)
index.js      ← Root-Einstiegspunkt
package.json
prisma/       ← Datenbank-Schema
```

> `configs/` NICHT hochladen — wird automatisch erstellt.

---

## Schritt 4 — Ersten Start

1. `DATABASE_URL` im Pelican Panel setzen
2. Bot starten — Prisma Migrationen laufen automatisch durch
3. Konsole zeigt fehlende IDs:
```
[WARN] [Startup] channels.welcome is not set in configs/config.yml
```
4. `configs/config.yml` befüllen → [[Configuration]]
5. Bot im Pelican Panel **neu starten** (Restart-Button)

---

## Neustart & Reload

Der Bot läuft unter **Sapphire.js** (grumpy-2.0 Branch). Es gibt keine Shell-Commands mehr (`reload`, `addons`, `stop` wurden entfernt).

Konfigurationsänderungen werden durch einen **Neustart über das Pelican Panel** übernommen.

---

## Bot einladen

```
https://discord.com/api/oauth2/authorize?client_id=BOT_ID&permissions=8&scope=applications.commands%20bot
```
`BOT_ID` = Application-ID aus dem Developer Portal
