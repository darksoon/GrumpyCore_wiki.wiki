# Temporary roles (`temproles`)

> 🇩🇪 [Deutsche Version](GrumpyTempRoles)

Assign roles for a limited time: Grumpy gives the role immediately and removes it automatically once it expires – even if the bot was offline in between.

| | |
|---|---|
| Addon toggle | `addons.temproles` in `config.yml` |
| Settings | no YAML – active assignments live in the database |
| Dashboard | yes – Members & moderation → Temporary roles |
| Channels/roles from config.yml | none |

## Purpose

- "VIP for one week" as a giveaway prize.
- An event role for a weekend.
- A probation role for new team members.

Independent of the tempban system in [moderation](GrumpyMod-EN).

## Setup

### In the dashboard

**Members & moderation → Temporary roles**: list of all running assignments with "expires". Use **Grant / extend role** to pick member, role and duration; use the remove icon to revoke a role immediately. The same rules as for `/temprole` apply.

![Temporary roles with expiry date](images/dashboard/temp-rollen-en.webp)

*Sample data: Temporary roles with expiry date*

### With commands

```
/temprole add user:@Name role:@VIP duration:7d reason:Giveaway
```

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/temprole add user role duration [reason]` | Manage Roles | Grants the role for the given duration. If a temporary assignment of the same role is already running it is **extended** (new end = now + duration). |
| `/temprole list [user]` | Manage Roles | Running temporary roles (up to 25), optionally filtered to one member, with remaining time. |
| `/temprole remove user role` | Manage Roles | Revokes the temporary role immediately. |

### Duration format

`30m`, `2h`, `1d`, combinable like `1d12h`; a plain number counts as minutes. Maximum: **365 days**.

## Settings

No YAML. For each assignment Grumpy stores: member, role, expiry time, reason and whether it is still active. A background job checks **every minute** and at startup for expired roles. If removal fails (e.g. missing permissions) Grumpy retries with increasing delay (up to hourly).

### Which roles are allowed?

Grumpy refuses the assignment if the role …

- is `@everyone` or managed by an integration,
- sits above Grumpy's highest role or Grumpy lacks "Manage Roles",
- is as high as or higher than your own highest role (server owner excepted),
- has dangerous permissions (e.g. Administrator, Manage Server/Roles/Channels, Ban, Kick, Moderate) or grants dashboard access – only administrators and the owner may do that.

In addition, a role the member holds **permanently** is not silently turned into a temporary one – Grumpy reports an error instead.

### Leaving and rejoining

If a member leaves and comes back (with sticky roles enabled in [welcome](GrumpyWelcome-EN)), a still-valid temporary role continues and ends at its original time. If it expired in the meantime or was revoked, it does not come back.

## Examples

### Scenario: giveaway prize

After `/giveaway end` the winner gets `/temprole add user:@Winner role:@VIP duration:30d reason:Giveaway July`. After 30 days Grumpy removes the role automatically.

### Scenario: extend

Run `/temprole add user:@Winner role:@VIP duration:7d` again – the assignment now runs 7 days from today.

## Troubleshooting

**"Role too high"** – Drag Grumpy's role above the target role in the server settings.

**"Role has dangerous permissions"** – Only administrators and the server owner may assign such roles temporarily.

**"Role already assigned permanently"** – The member already has the role without a time limit. Remove it normally first, then assign it temporarily.

**"Invalid duration" / "too long"** – Check the format (`2h`, `1d`), maximum 365 days.

## See also

- [Moderation](GrumpyMod-EN) – tempban and timeout
- [Giveaways](GrumpyGiveaways-EN)
- [Permission model](Permissions-EN)
- [Dashboard: members & moderation](Dashboard-Members-EN)
