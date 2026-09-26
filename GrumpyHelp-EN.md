# Help (`help`)

> 🇩🇪 [Deutsche Version](GrumpyHelp)

An automatically maintained **help hub**: an embed in the help channel with a module dropdown and quick-action buttons. Every member receives the commands of the chosen module as a private reply – no channel spam.

| | |
|---|---|
| Addon toggle | `addons.help` in `config.yml` |
| Settings | `configs/modules/help.yml` (dashboard: Modules → Help) |
| Dashboard | yes – settings only (Modules → Help) |
| Channels/roles from config.yml | `channels.help` (hub channel), `channels.support` and `channels.verify` (targets of the quick actions) |

## Purpose

- New members find every feature in one place.
- The dropdown only shows **enabled** modules (disabled addons are hidden).
- Team commands appear in a module's help only for members with moderation permissions (Moderate Members, Kick Members, Ban Members, Manage Messages or Manage Server).
- Up to five **quick actions** below the dropdown: jump to a channel or the built-in actions "Open ticket" / "Verify".

## Setup

### In the dashboard

1. **Channels & roles**: set the **Help** channel (`channels.help`).
2. **Modules → Help**: adjust the embed text, quick actions and custom module descriptions, then save.
3. The hub appears automatically on the next bot start – or immediately with `/help redeploy`.

### With commands

1. `/settings channel key:help channel:#help`
2. `/help redeploy` – posts the hub.
3. After changing `help.yml`: `/help reload` – updates the existing hub **in place** (does not post a new one).

> On startup Grumpy checks the saved hub: if the message still exists it is edited; if it is missing, it is posted again.

## Commands

| Command | Who may use it | What happens |
|---|---|---|
| `/help show` | Everyone | Shows the help hub privately (only visible to you). |
| `/help module name` | Everyone | Command list of one module (autocomplete, enabled modules only). Team commands only with moderation permissions. |
| `/help redeploy` | Manage Server | Posts the hub again in `channels.help`. The old message is deleted only once the new one is live. |
| `/help reload` | Manage Server | Reloads `help.yml` and updates the existing hub. |

## Settings

File: `configs/modules/help.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Help hub enabled |
| `embed` | "📚 Command Overview" | Embed: title, description, colour, images, author, footer, fields, timestamp – see [Configuration](Configuration-EN#embed-fields) |
| `quickActions[].label` | – | Button label (max. 80 characters) |
| `quickActions[].emoji` | `""` | Emoji |
| `quickActions[].style` | `Secondary` | Style: `Primary` (blue), `Secondary` (grey), `Success` (green), `Danger` (red) |
| `quickActions[].jumpToChannelId` | – | Jumps to channel (channel ID) |
| `quickActions[].action` | – | Action: `ticket` (points to `channels.support`) or `verify` (points to `channels.verify`) |
| `moduleDescriptions` | `{}` | Custom module descriptions: module key → text. Empty = default text |

Default quick actions: "Open a ticket" (🎫, `ticket`) and "Verifizieren" (✅, `verify`). Each quick action uses either `jumpToChannelId` **or** `action`. Maximum 5 buttons.

## Examples

### Scenario: add a rules button

```yaml
quickActions:
  - label: Open ticket
    emoji: "🎫"
    style: Primary
    action: ticket
  - label: Rules
    emoji: "📜"
    style: Secondary
    jumpToChannelId: "123456789012345678"
moduleDescriptions:
  leveling: "Earn XP in chat and voice – /rank shows your progress."
```

Then run `/help reload`.

## Troubleshooting

**Hub does not appear** – `channels.help` is empty or not a text channel (log: `channels.help not set`). Set the channel, then `/help redeploy`.

**Changes to `help.yml` are not visible** – `/help reload` only edits a hub that is already posted. If there is none yet, run `/help redeploy` first.

**Quick action "Open ticket" reports a missing channel** – `channels.support` is not set. For "Verify" it is `channels.verify`.

**Module missing from the dropdown** – The addon is disabled in `config.yml`.

## See also

- [Command reference](Command-Reference-EN)
- [Tickets](GrumpyTickets-EN) · [Welcome & verification](GrumpyWelcome-EN)
- [Settings (`/settings`)](GrumpySettings-EN)
