# GrumpyMC

Zeigt den aktuellen Minecraft-Server-Status in einem Discord-Channel an.

---

## Anzeige

```
🟢 Server ONLINE
Spieler:  7/50
Version:  1.21.x
MOTD:     Welcome to Minetechworld.de
Letzte Aktualisierung: 14:32 Uhr
```

Bei Offline: `🔴 Server OFFLINE`

---

## Funktionsweise

- Pingt den MC-Server alle **5 Minuten** (Standard)
- Das Embed wird **editiert** — kein Channel-Spam
- Funktioniert mit **jedem** MC-Server ohne Plugins (Standard SLP-Protokoll)
- Kompatibel mit Youer (NeoForge + Paper Hybrid)

---

## Einrichtung

1. Channel-ID in `configs/config.yml`:
```yaml
channels:
  mc-status: "CHANNEL_ID"
```

2. Server-Details in `configs/GrumpyMC/config.yml`:
```yaml
mc-host: "dein-server.de"
mc-port: 25565
update-interval: 300      # Sekunden (300 = 5 Min)
```

3. Nach erstem Start Message-ID aus Konsole kopieren → in `configs/config.yml` unter `message-ids.mc-status` eintragen → `reload`

---

## Chat-Bridge

Für Discord ↔ Minecraft Chat empfehlen wir **DiscordSRV** — ein separates Plugin.  
Kompatibel mit Paper/Spigot/Purpur und Youer.

→ [docs.discordsrv.com](https://docs.discordsrv.com)
