# Berechtigungen — Wer darf was

## Übersicht

| Aktion | Supporter | Moderator | Admin |
|---|---|---|---|
| `/mod warn` | ✅ | ✅ | ✅ |
| `/mod timeout` | ✅ | ✅ | ✅ |
| `/mod kick` | ❌ | ✅ | ✅ |
| `/mod ban` | ❌ | ✅ | ✅ |
| `/mod unban` | ❌ | ✅ | ✅ |
| `/mod warns @user` | ✅ | ✅ | ✅ |
| `/mod unwarn [id]` | ❌ | ✅ | ✅ |
| `/mod clearwarns` | ❌ | ❌ | ✅ |
| `/history @user` | ✅ | ✅ | ✅ |
| `/report` einreichen | Alle | Alle | Alle |
| Report-Buttons nutzen | ✅ | ✅ | ✅ |
| Ticket Claim/Close | ✅ | ✅ | ✅ |
| Ticket Priorität | ✅ | ✅ | ✅ |
| `/preview` | ❌ | ❌ | ✅ |
| `/botstatus` | ❌ | ❌ | ✅ |
| News posten (DM) | ❌ | ❌ | ✅* |

*Kann für bestimmte User-IDs in der News-Modul-Config freigegeben werden.

---

## Rollen-Hierarchie

Du kannst nur User moderieren die einen **niedrigeren Rang** haben als du. Der Bot prüft das automatisch.

---

## Supporter einrichten

In `configs/config.yml`:
```yaml
roles:
  support:
    - "SUPPORTER_ID"
    - "MOD_ID"
    - "ADMIN_ID"
```

Gilt für alle konfigurierten Ticket-Panel-Channels.

**Discord-Berechtigung:** "Threads verwalten" im Support-Channel geben → alle Ticket-Threads automatisch sichtbar.

---

## Commands konfigurieren

**Server-Einstellungen → Integrationen → Grumpy [BOT]**

Dort kannst du für jeden Command einstellen welche Rollen ihn nutzen dürfen und in welchen Channels er verfügbar ist.
