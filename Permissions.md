# Berechtigungen — Wer darf was

## Übersicht

| Aktion | Supporter | Moderator | Admin |
|---|---|---|---|
| `/mod warn` | ✅ | ✅ | ✅ |
| `/mod note` | ✅ | ✅ | ✅ |
| `/mod mute` (Timeout) | ✅ | ✅ | ✅ |
| `/mod unmute` | ✅ | ✅ | ✅ |
| `/mod kick` | ❌ | ✅ | ✅ |
| `/mod ban` | ❌ | ✅ | ✅ |
| `/mod softban` | ❌ | ✅ | ✅ |
| `/mod history` | ✅ | ✅ | ✅ |
| `/mod unwarn <id>` | ❌ | ✅ | ✅ |
| `/mod clear` | ❌ | ✅ | ✅ |
| `/mod reload` | ❌ | ❌ | ✅ |
| `/report` einreichen | Alle | Alle | Alle |
| Ticket Claim/Close (Buttons) | ✅ | ✅ | ✅ |
| `/ticket transfer` | ✅ | ✅ | ✅ |
| `/tickets force-close` | ❌ | ❌ | ✅ |
| `/tickets reopen` | ❌ | ❌ | ✅ |
| `/tickets history` | ❌ | ❌ | ✅ |
| `/welcome preview*` | ❌ | ❌ | ✅ |
| `/welcome setup-verify` | ❌ | ❌ | ✅ |
| `/tickets setup-panel` | ❌ | ❌ | ✅ |
| `/botstatus` | ❌ | ❌ | ✅ |
| News posten (DM) | ❌ | ❌ | ✅* |
| `/voice rename` / `lock` / `limit` / `kick` / `trust` / `untrust` / `transfer` | Channel-Owner | Channel-Owner | Channel-Owner |
| `/voice claim` / `info` | Jeder im Channel | Jeder im Channel | Jeder im Channel |
| `/voice reload` | ❌ | ❌ | ✅ |
| `/help show` / `module` | Alle | Alle | Alle |
| `/help redeploy` / `reload` | ❌ | ❌ | ✅ |
| `/cmd <name>` | Alle (oder per `allowed-role`) | Alle | Alle |
| `/cc list` / `info` | Alle | Alle | Alle |
| `/cc add` / `edit` / `delete` | ❌ | ❌ | ✅ |

*News-Posts sind auf User-IDs beschränkt, die in `configs/modules/news.yml > adminIds` eingetragen sind.

> Diese Tabelle entspricht den Default-Permissions. Über **Server-Einstellungen → Integrationen → GrumpyCore** kannst du jeden Command pro Rolle/Channel feinjustieren.

---

## Rollen-Hierarchie

Du kannst nur User moderieren, die einen **niedrigeren Rang** haben als du. Der Bot prüft das automatisch.

---

## Support-Rollen einrichten

In `configs/config.yml`:

```yaml
roles:
  support:
    - "SUPPORTER_ROLE_ID"
    - "MOD_ROLE_ID"
    - "ADMIN_ROLE_ID"
```

Diese Liste gilt als **globaler Fallback**. Pro Ticket-Kategorie kann zusätzlich `staffRoleIds` in `tickets.yml` gesetzt werden — dann gewinnt diese spezifische Liste für die Kategorie.

**Discord-Berechtigung:** „Threads verwalten" / „Channels anzeigen" im Ticket-Bereich vergeben → alle Ticket-Channels automatisch sichtbar.

---

## Commands konfigurieren

**Server-Einstellungen → Integrationen → GrumpyCore [BOT]**

Dort kannst du für jeden Command einstellen, welche Rollen ihn nutzen dürfen und in welchen Channels er verfügbar ist.

> Da der Bot **per-guild Slash-Commands** verwendet, sind Änderungen sofort aktiv — kein 1h-Cache.
