# Voice-Commands

Alle `/voice`-Subcommands. Außer `/voice claim`, `/voice info` und `/voice reload` müssen die Commands **innerhalb des eigenen Voice-Channels** aufgerufen werden.

---

## /voice rename

```
/voice rename <name>
```

Den eigenen Voice-Channel umbenennen.

| Parameter | Beschreibung |
|---|---|
| `name` | Neuer Channel-Name (Discord-Limit: 100 Zeichen) |

**Cooldown:** 5 Minuten pro Channel — schützt Discords Rate-Limit (2 Renames pro 10 Minuten).

**Berechtigung:** Channel-Owner

---

## /voice lock · /voice unlock

```
/voice lock
/voice unlock
```

Sperrt / entsperrt den Channel. Im gelockten Zustand kommen nur **Trusted User** (siehe `/voice trust`) und der Owner rein.

**Berechtigung:** Channel-Owner

---

## /voice limit

```
/voice limit <count>
```

Setzt das User-Limit.

| Parameter | Beschreibung |
|---|---|
| `count` | 0 = unlimited, 1–99 = Hard-Limit |

**Berechtigung:** Channel-Owner

---

## /voice kick

```
/voice kick <user>
```

Wirft einen User aus dem Channel. Der User muss aktuell im Channel sein.

**Berechtigung:** Channel-Owner

---

## /voice trust · /voice untrust

```
/voice trust <user>
/voice untrust <user>
```

Erlaubt einem User den Channel zu betreten — auch wenn der Channel **gelockt** ist.

**Berechtigung:** Channel-Owner

---

## /voice transfer

```
/voice transfer <user>
```

Überträgt das Owner-Recht an einen anderen User. Der neue Owner bekommt die Owner-Permissions, der alte verliert sie.

**Bedingung:** Ziel-User muss aktuell im Channel sein.

**Berechtigung:** Channel-Owner

---

## /voice claim

```
/voice claim
```

Übernimmt einen Channel, dessen Owner **nicht mehr im Channel** ist. Verhindert Hijacking solange der Owner anwesend ist.

**Berechtigung:** Jeder, der aktuell im Channel sitzt

---

## /voice info

```
/voice info
```

Zeigt:
- Owner
- Aktuelles User-Limit
- Lock-Status
- Trust-Liste
- Erstellungs-Zeitpunkt

Reply: ephemeral embed.

**Berechtigung:** Jeder, der aktuell im Channel sitzt

---

## /voice reload

```
/voice reload
```

Lädt `configs/modules/voice.yml` neu — neue Settings sofort aktiv, kein Bot-Restart.

**Berechtigung:** Server verwalten

---

## Tipps

- **Rename-Cooldown beachten** — wenn der Bot rate-limitet wird, blockiert das auch andere Discord-API-Calls. 5 Minuten warten.
- **Trust + Lock** ist die saubere „Nur Freunde rein"-Variante: einmal `lock`, dann gewünschte User `trust`'en.
- **Transfer vor Disconnect** — wenn du deinen Channel weitergeben willst, mach erst `/voice transfer @user`, dann disconnect. Sonst muss der Übernehmer warten bis du den Channel verlässt und dann `/voice claim` machen.
