# Giveaways (`giveaways`)

> 🇩🇪 [Deutsche Version](GrumpyGiveaways)

Timed giveaways with an entry button, automatic drawing and rerolls.

| | |
|---|---|
| Addon toggle | `addons.giveaways` in `config.yml` |
| Settings | no YAML, everything is stored in the database |
| Dashboard | yes – Verwalten → Verlosungen (start, end early, reroll) |
| Channels/roles from config.yml | none |

## Purpose

- You start a giveaway with a prize, duration, number of winners and an optional required role.
- Members enter via a button; clicking again withdraws the entry.
- At the end Grumpy randomly draws the winners, updates the message and announces them. If there are fewer entrants than winner slots, all entrants win.
- A reroll draws new winners from the same entrants (previous winners are not excluded).

The expiry check runs every 30 seconds. Giveaways that became due during a restart are drawn right after startup.

## Setup

### In the dashboard

**Verwalten → Verlosungen** shows running and ended giveaways with entrant count, end time and who started them.

![Giveaways: new giveaway, running and ended ones](images/dashboard/verlosungen.webp)

*Sample data: Giveaways: new giveaway, running and ended ones*

- **Neue Verlosung** (new giveaway): fill in channel, **Preis** (prize), **Anzahl Gewinner** (1–20), **Ende** (date/time) and optionally **Nur mit Rolle** (required role), then create.
- **Jetzt beenden** (end now): draws the winners immediately.
- **Neu auslosen** (reroll): for ended giveaways, draws new winners.

Every action asks for confirmation first and is written to the audit log.

### Via command

No setup needed. Run `/giveaway start` in the desired channel (or with `channel`).

## Commands

| Command | Who | What happens |
|---|---|---|
| `/giveaway start duration prize [winners] [required-role] [channel]` | "Manage Server" (and send permission in the target channel) | Starts the giveaway. `duration` e.g. `30m`, `1h`, `3d`, `1d12h` (plain number = minutes, max. 366 days). `winners` 1–20, default 1. `required-role`: only members with this role can enter. `channel`: text or announcement channel, default is the current one. |
| `/giveaway end id` | "Manage Server" | Ends a running giveaway immediately and draws the winners. `id` via autocomplete (prize). |
| `/giveaway reroll id` | "Manage Server" | Draws new winners for an ended giveaway. Autocomplete shows the most recently ended ones. |
| `/giveaway list` | "Manage Server" | Lists running giveaways with channel, remaining time and short ID (ephemeral). |
| "Enter" button | Everyone (with the required role, if set) | Enter or leave the giveaway. |

"Manage Server" is the command's default permission in Discord; you can adjust it under **Server Settings → Integrations**.

## Settings

The module has no YAML. Per giveaway Grumpy stores in the database:

| Field | Meaning |
|---|---|
| Prize | Text, max. 256 characters (dashboard: 200) |
| Channel / message | Where the giveaway is posted |
| Number of winners | 1–20 |
| Required role | Optional; without it, entering is not possible |
| Started by | Who created the giveaway |
| End | Time of the draw |
| Status | running / ended / rerolled |
| Entrants | One entry per member |

## Examples

### Scenario: weekend giveaway for boosters

```
/giveaway start duration:2d prize:Nitro Classic winners:1 required-role:@Server Booster channel:#giveaways
```

Only boosters can enter. After two days Grumpy draws the winner and pings them.

### Scenario: the winner doesn't respond

After the draw the winner doesn't get in touch. `/giveaway reroll id:Nitro Classic` (pick it from autocomplete) draws a new winner – or use **Neu auslosen** in the dashboard.

## Troubleshooting

**"Invalid duration"** – Use a format like `90m`, `2h`, `1d12h`; more than 366 days is not allowed.

**Member can't enter** – The giveaway has a required role the member lacks. Grumpy tells them via an ephemeral reply.

**Giveaway doesn't show up in `/giveaway end`** – It has already ended. For ended giveaways there is only `/giveaway reroll`.

**Message could not be posted** – Grumpy lacks permissions in the target channel ("Send Messages", "Embed Links"). The giveaway is then not created at all.

## See also

- [Events](GrumpyEvents-EN)
- [Dashboard: Members & Moderation](Dashboard-Members-EN)
