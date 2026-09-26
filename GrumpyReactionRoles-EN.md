# Self-assignable roles (`reactionroles`)

> 🇩🇪 [Deutsche Version](GrumpyReactionRoles)

Members pick roles themselves – via button or select menu in a panel that Grumpy posts into a channel. Typical for ping roles, games, pronouns or colours.

| | |
|---|---|
| Addon toggle | `addons.reactionroles` in `config.yml` |
| Settings | `configs/modules/reactionroles.yml` (dashboard: Modules → Self-assignable roles); panels, groups and roles live in the database |
| Dashboard | yes – Content & automations → Self-assignable roles |
| Channels/roles from config.yml | none |

## Purpose

A **panel** is an embed message with title, description and colour. It holds up to **5 groups** (Discord allows 5 rows per message). Each group is either:

- **Buttons** – a click toggles the role on or off, or
- **Dropdown (select menu)** – you pick roles from a list; deselected roles are removed.

Each group holds up to **25 roles**. Per group you can also set:

- **Max. selection** – `0` = unlimited, `1` = exclusive (with buttons Grumpy automatically swaps the old role for the new one), otherwise the maximum.
- **Required role** – only members with this role may choose in the group (e.g. "Verified").
- **Placeholder** for the dropdown.

## Setup

### In the dashboard

1. Open **Content & automations → Self-assignable roles**. Editing requires "Manage Roles"; otherwise you can only view.
2. Create a **new panel**: channel, title, description, colour.
3. **Add group**: style (buttons or select menu), max. selection, required role, heading.
4. **Add role**: role, label, emoji, description (select menu only), button colour (blue, grey, green, red). Groups and roles can be reordered with "up/down".
5. Click **Post**. After changes the dashboard shows "Update" – the existing message is then edited.

![Self-assignable roles: panel with a button group and a select-menu group](images/dashboard/reaction-roles-en.webp)

*Sample data: Self-assignable roles: panel with a button group and a select-menu group*

### Via commands

1. `/reactionrole panel create channel:#roles title:"Pick your roles"`
2. `/reactionrole group add panel-id:… style:Buttons max:0`
3. `/reactionrole role add panel-id:… group-id:… role:@Minecraft emoji:⛏️`
4. `/reactionrole panel deploy panel-id:…`

Choose `panel-id` and `group-id` conveniently via autocomplete.

## Commands

All commands require **Manage Roles**.

| Command | Who may | What happens |
|---|---|---|
| `/reactionrole panel create channel title [description] [color]` | Manage Roles | Creates a new panel (not posted yet). Colour as `#RRGGBB`, otherwise `defaultColor`. |
| `/reactionrole panel edit panel-id [title] [description] [color]` | Manage Roles | Changes title, description or colour. Post again afterwards. |
| `/reactionrole panel delete panel-id` | Manage Roles | Deletes the panel including its Discord message. |
| `/reactionrole panel deploy panel-id` | Manage Roles | Posts the panel or updates the existing message. |
| `/reactionrole panel list` | Manage Roles | All panels with channel and status (posted / not posted). |
| `/reactionrole panel info panel-id` | Manage Roles | Details: groups, roles, max. selection, required role. |
| `/reactionrole group add panel-id style [label] [max] [required-role] [placeholder]` | Manage Roles | Adds a group. `style`: buttons or dropdown. `max` 0–25. |
| `/reactionrole group remove panel-id group-id` | Manage Roles | Removes the group with all its roles. |
| `/reactionrole role add panel-id group-id role [label] [emoji] [description] [style]` | Manage Roles | Adds a role. `label` max. 80 characters, `description` max. 100 (dropdown only), `style` = button colour. |
| `/reactionrole role remove panel-id group-id role` | Manage Roles | Removes the role from the group. |

After changing groups or roles Grumpy reminds you to run `/reactionrole panel deploy`.

## Settings

File: `configs/modules/reactionroles.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Reaction roles active. Off = buttons and menus reply "disabled". |
| `defaultColor` | `#5865F2` | Default colour for new panels (`#RRGGBB`). |

Stored in the database per **panel**: channel, title, description, colour, message ID; per **group**: style, heading, max. selection, required role, placeholder, order; per **role**: role ID, label, emoji, description, button colour, order.

### Protection against privilege escalation

When a role is added, Grumpy checks (identically in the command and the dashboard):

- You need "Manage Roles" yourself, and the role must be **below your highest role**.
- The role must be below Grumpy's highest role.
- Managed roles (bots, integrations, booster) and `@everyone` are not allowed.
- Roles with staff/admin permissions (e.g. Administrator, Manage Roles, Ban) may only be added to a panel by an **administrator**. Roles that grant dashboard access count the same.

In addition, Grumpy checks **on every click**: if a role has gained staff permissions afterwards or now grants dashboard access, it is **not** handed out – even if an administrator set it up earlier. The member sees "This role now carries sensitive permissions — self-assignment blocked." or, in a select menu, "sensitive permissions — blocked". Removing the role still works.

## Examples

### Scenario: notification roles via buttons

Group `style:Buttons max:0`, roles "Update ping", "Event ping", "Stream ping". Each click toggles the respective role.

### Scenario: exactly one colour

Group `style:Buttons max:1` with colour roles. When someone clicks a new colour, Grumpy removes the old one automatically.

### Scenario: game selection for verified members only

Group `style:Dropdown max:5 required-role:@Member placeholder:"Your games…"`. Without the "Member" role Grumpy rejects the selection.

## Troubleshooting

**"Too high in the hierarchy"** – the role is above Grumpy's highest role. Move Grumpy's role up in the server settings.

**"Equal to or above your highest role"** – you can only add roles below your own highest role.

**"Carries staff/admin permissions"** – only an administrator may add such roles to a panel.

**Panel message deleted** – Grumpy notices and forgets the message. Post it again with `/reactionrole panel deploy` (or "Post" in the dashboard).

**"Too many action rows" / "at most 5 groups"** – Discord allows 5 rows per message. Reduce groups or create a second panel.

**"This group no longer exists"** on click – the posted panel is outdated. Post it again.

**"I don't have the SendMessages permission"** – Grumpy needs "Send Messages" and "View Channel" in the target channel.

## See also

- [Dashboard: content & automations](Dashboard-Content-EN)
- [Permission model](Permissions-EN)
- [Temporary roles](GrumpyTempRoles-EN)
- [Levels & XP](GrumpyLeveling-EN)
