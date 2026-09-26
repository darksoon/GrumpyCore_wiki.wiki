# Invites (`invites`)

> 🇩🇪 [Deutsche Version](GrumpyInvites)

On every join Grumpy detects which invite link was used, counts per inviter and hands out reward roles once a threshold is reached.

| | |
|---|---|
| Addon toggle | `addons.invites` in `config.yml` |
| Settings | `configs/modules/invites.yml` (dashboard: Modules → Einladungen) |
| Dashboard | yes – Members & moderation → Invites (leaderboard, bonus invites) |
| Channels/roles from config.yml | none |

## Purpose

- **Who brings new people?** Leaderboard of inviters.
- **Reward them:** a role from e.g. 5 or 25 invites.
- **Transparency:** optional log channel "X joined – invited by Y".

Tracking only happens on the main server (`guildId`). Bots are not counted.

### How counting works

On start Grumpy remembers all invites with their use counters. When someone joins it compares the counters and thereby finds the link that was used. New and deleted invites are tracked continuously.

| Value | Meaning |
|---|---|
| **Regular** | Joins via this person's invites who are still on the server and weren't "suspicious". |
| **Bonus** | Invites manually credited (or removed) by admins. |
| **Total** | Regular + bonus – counts for the leaderboard and reward roles. |
| **Left again** | Invitees who left the server (no longer counted). |
| **Suspicious (new account)** | Account was younger than `fakeThresholdDays` days at join – logged, but not counted. |

Joins via the **vanity link** (custom server URL) are detected but not attributed to an inviter. Joins that can't be attributed (e.g. via Server Discovery) show up as "could not be determined".

**Reward roles** are granted as soon as the total reaches the threshold – on the next join via one of that person's links or on a bonus credit. They are **never removed automatically**. Before every grant Grumpy checks again: no role with staff permissions or dashboard access, no managed role, nothing above Grumpy's highest role.

## Setup

### In the dashboard

1. Open **Modules → Einladungen** (editable on the main server only): set the "fake" threshold, log channel and reward roles.
2. Under **Members & moderation → Invites** you see the leaderboard (regular, bonus, total) and can grant bonus invites (positive = credit, negative = remove, max. ±10,000). You cannot credit a positive bonus to yourself there (except as the server owner).
3. Newly entered reward roles must be below your highest role and may not carry staff permissions (unless you are an administrator) – otherwise nothing is saved.

![Invite leaderboard with real and bonus invites](images/dashboard/einladungen-en.webp)

*Sample data: Invite leaderboard with real and bonus invites*

### Via commands

1. Edit `configs/modules/invites.yml`.
2. Run `/invites reload` – the file is re-read without a restart.

> Grumpy needs **Manage Server** to read the invite list, and **Manage Roles** for reward roles (roles below Grumpy's highest role).

## Commands

| Command | Who may | What happens |
|---|---|---|
| `/invites stats [user]` | Everyone | Stats for you or a member: total, regular, bonus, left again, suspicious. |
| `/invites leaderboard [limit]` | Everyone | Top inviters by total (default 10, max. 25). |
| `/invites bonus user amount` | Manage Server | Credit (positive) or remove (negative) bonus invites, max. ±10,000, not 0. Re-checks reward roles afterwards. |
| `/invites reload` | Manage Server | Re-reads `invites.yml`. |

## Settings

File: `configs/modules/invites.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Invite tracking active. |
| `fakeThresholdDays` | `7` | **Suspiciously new if account is younger than (days)** (suspiciously new if the account is younger than, in days). 0–365, 0 = off. Such joins don't count for the leaderboard and rewards. |
| `logChannelId` | `""` | Log channel for "X joined – invited by Y". Empty = don't post. |
| `rewardRoles[].invites` | – | Required invites (total), from 1. |
| `rewardRoles[].roleId` | – | Role granted at that point. |

## Examples

### Scenario: recruiter roles

```yaml
fakeThresholdDays: 14
logChannelId: "555555555555555555"
rewardRoles:
  - invites: 5
    roleId: "666666666666666666"    # "Recruiter"
  - invites: 25
    roleId: "777777777777777777"    # "Ambassador"
```

Freshly created accounts (under 14 days) are flagged in the log: "⚠️ new account – doesn't count for rewards".

### Scenario: crediting invites from a partner campaign

A member invited 10 people via an old, deleted link:

```
/invites bonus user:@Mira amount:10
```

## Troubleshooting

**All joins show as "could not be determined"** – Grumpy lacks "Manage Server" and can't read the invite list. Grant it and restart the bot.

**Inviter doesn't get a role** – total still below the threshold, the join was "suspicious", Grumpy lacks "Manage Roles", or the role is above Grumpy's highest role or is a managed role.

**Numbers go down** – people who leave the server no longer count as "regular". That's intentional.

**Invites from before setup are missing** – counting starts when the module is running. Add old values via bonus.

## See also

- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Welcome & verification](GrumpyWelcome-EN)
- [Levels & XP](GrumpyLeveling-EN)
