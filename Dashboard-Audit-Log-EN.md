# Dashboard: Audit log

> 🇩🇪 [Deutsche Version](Dashboard-Audit-Log)

Every change made through the dashboard is logged. That way you always know **who changed what and when**.

## Where entries end up

| Place | What you see there |
|---|---|
| Database, table `DashboardAudit` | Permanent record: server, Discord ID and name, area, target, summary (up to 1000 characters), time |
| Mod log channel (`channels.mod-log`) | Embed **"🖥️ Dashboard-Änderung"** with the fields **Von** (by), **Bereich** (area) and **Änderung** (change) |
| [Overview](Dashboard-Overview-EN) → **Letzte Aktivität** | "*name* hat im Dashboard *target* geändert" |

![“Letzte Aktivität” with tickets, moderation, giveaways and dashboard changes](images/dashboard/audit-aktivitaet.webp)

*Sample data: “Letzte Aktivität” with tickets, moderation, giveaways and dashboard changes*

The embed only goes to the mod log **of the same server**: changes on another server are stored in the database but don't appear in the main server's mod log (other people read along there). If no valid mod log channel is set, only the embed is skipped – the database entry is still written. The embed pings nobody.

There is no separate audit log menu in the dashboard. Older entries can be found in the mod log channel or directly in the database.

## What is logged

| Area (`action`) | Examples |
|---|---|
| `addon` | module on/off |
| `settings` | module settings – with the list of changed fields |
| `core` | channels & roles |
| `dashboard-access` | role rules enabled/disabled, number of roles |
| `server-backup` | backup exported, import with counts created/changed/skipped/errors |
| `mod` | moderation actions from the case history (with case ID `P-…`) |
| `tickets` | claimed, unclaimed, closed, member added/removed, panel reposted |
| `roles` | role created, edited (with changed permissions), moved, deleted, given to/taken from a member – see [Roles](Dashboard-Roles-EN) |
| `giveaway` | started, ended early, rerolled |
| `minecraft` | power actions (start, stop, restart) |
| `leveling`, `temproles`, `invites`, `starboard`, `suggestions`, `birthdays`, `radio` | actions on the respective member pages; for `radio` also stations created, edited, deleted |
| `customcmd`, `triggers`, `embed`, `announcements`, `events`, `polls`, `rss`/`youtube`/`twitch`, `serverstats`, `reactionroles` | create, change, delete, send under [Content & automations](Dashboard-Content-EN) |

Moderation actions additionally appear in the moderation module's mod log as usual ([Moderation](GrumpyMod-EN)).

## Masking secret values

If someone changes a secret field (e.g. `pelican.apiKey`), the log only contains the field name with the suffix **"(geheim)"** (secret) – never the value. Such values are never shown in the browser either, see [Settings](Dashboard-Settings-EN#secret-values).

## Example

An admin changes the anti-spam threshold in the **Moderation** settings editor. The mod log shows:

> **🖥️ Dashboard-Änderung**
> **Von:** Sven · **Bereich:** settings · mod
> **Änderung:** autoMod.antiSpam.messages

## See also

- [Dashboard – getting in & access](Dashboard-EN)
- [Backups & logs](Backups-and-Logs-EN)
