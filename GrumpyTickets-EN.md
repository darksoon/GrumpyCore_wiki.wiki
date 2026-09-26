# Tickets (`tickets`)

> 🇩🇪 [Deutsche Version](GrumpyTickets)

Private support through ticket channels: members pick a category in the panel, optionally fill in a form and get their own channel with the responsible team. Closing a ticket produces a transcript, a log entry and, if enabled, a rating prompt.

| | |
|---|---|
| Addon toggle | `addons.tickets` in `config.yml` |
| Settings | `configs/modules/tickets.yml` (dashboard: Modules → Tickets) |
| Dashboard | yes – Manage → Tickets (list, transcripts, actions, repost panels) |
| Channels/roles from config.yml | `channels.support` (fallback for the panel channel), `channels.ticket-log` (log and fallback for transcripts) |

## Purpose

- **Multiple panels**, each with up to 25 categories (dropdown or buttons).
- **Forms** (Discord modal, up to 5 fields) before opening – the answers appear in the ticket and in the dashboard.
- **Team roles per category**: only these roles see the ticket and may claim it.
- **Transcripts** as HTML, text or both, posted to the transcript channel.
- **Auto-close** on inactivity, **rating** (1–5 stars) after closing, **reopen**, **transfer** to another category, **statistics**.

## Setup

### In the dashboard

1. **Channels & roles**: set `channels.support` (panel channel) and `channels.ticket-log` (log).
2. **Modules → Tickets**: create a panel (ID, channel, "Selection as" layout) and add categories. For each category set at least the **ticket category** (Discord category under which ticket channels are created) and the **team roles**, optionally a form.
3. Save – changes apply immediately.
4. **Manage → Tickets → Ticket panels → Repost** to put the panel into its channel.

![Ticket list with status, rating and ticket panels](images/dashboard/tickets.webp)

*Sample data: Ticket list with status, rating and ticket panels*

### With commands

1. Edit `configs/modules/tickets.yml` (created on first start with a sample panel `support`).
2. `/tickets reload` – reloads and validates the file.
3. `/tickets setup-panel panel-id:support` – posts the panel.

> On startup Grumpy automatically posts every enabled panel that has no panel message yet (or whose saved message was deleted). The message ID is stored in the database.

## Commands

### Administration – `/tickets`

| Command | Who may use it | What happens |
|---|---|---|
| `/tickets setup-panel panel-id` | Manage Server | Posts the panel into its channel (without its own channel: `channels.support`). |
| `/tickets list-panels` | Manage Server | Lists all panels with status, channel, number of categories and layout. |
| `/tickets show` | Manage Server | Shows the current settings (log/transcript channel, naming scheme, transcripts, panels). |
| `/tickets set-channel feature:transcript channel` | Manage Server | Sets `transcriptChannelId` in `tickets.yml`. The log channel comes from `config.yml`. |
| `/tickets history user` | Manage Server | A member's ticket history (open/closed, category, timestamps). |
| `/tickets force-close id [reason]` | Manage Server | Closes a ticket by number from anywhere – with transcript. If the channel is already gone, it is only closed in the database. |
| `/tickets reopen id` | Manage Server | Reopens a closed ticket in a new channel (`ticket-<no>-reopened`). |
| `/tickets stats [days]` | Manage Server | Statistics: total/open/closed, avg. rating, avg. time to claim and to close, per category. Without `days` = all time. |
| `/tickets reload` | Manage Server | Reloads `tickets.yml` and restarts the auto-close runner with the new values. |

### Inside a ticket – `/ticket`

Only usable in an open ticket channel.

| Command | Who may use it | What happens |
|---|---|---|
| `/ticket close [reason]` | Creator or team role of the category | Closes the ticket: transcript, log, rating, the channel is deleted shortly after. |
| `/ticket claim` | Team role of the category | Claims the ticket (only if the category is claimable). |
| `/ticket unclaim` | Whoever claimed it | Releases the ticket. |
| `/ticket info` | Everyone in the ticket | Creator, category, status, claim, opening time and form answers. |
| `/ticket transfer category` | Team role of the category | Moves the ticket to another category **of the same panel** (category ID from `tickets.yml`). |

The buttons in the ticket (**Claim**, **Close** with optional reason) do the same as the commands.

## Settings

File: `configs/modules/tickets.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Tickets enabled |
| `transcriptChannelId` | `"0"` | Transcript channel. `0` = `channels.ticket-log` from `config.yml` |
| `namingFormat` | `ticket-{user}-{id}` | Channel name. `{user}` = sanitized username, `{id}` = ticket number (padded to 4 digits) |
| `transcripts.enabled` | `true` | Store transcripts |
| `transcripts.format` | `html` | Transcript format: `html`, `text` or `both` |
| `autoClose.enabled` | `true` | Close inactive tickets (the deadline is set per category) |
| `autoClose.checkIntervalMinutes` | `30` | Check interval (minutes), 5–1440 |
| `autoClose.warnBeforeMinutes` | `0` | Warning in the ticket (minutes before), `0` = no warning |
| `rating.enabled` | `true` | Rating after closing |
| `rating.dmOwner` | `true` | Ask via DM. Off = ask in the ticket channel (the channel then stays for 5 minutes) |
| `rating.promptTitle` | `How was your support experience?` | Prompt title |
| `rating.promptMessage` | (text with `{{id}}`, `{{guild}}`) | Prompt text |
| `rating.thanksMessage` | `Thanks for your feedback! ⭐` | Thank-you text |
| `panels[].id` | – | Panel ID, e.g. `support` – used by `/tickets setup-panel` |
| `panels[].enabled` | `true` | Panel enabled |
| `panels[].channelId` | – | Panel channel. `0` = `channels.support` |
| `panels[].embed` | support embed | Embed: title, description, colour, images, author, footer, fields, timestamp – see [Configuration](Configuration-EN#embed-fields) |
| `panels[].layout` | `select-menu` | Selection as `select-menu` (dropdown) or `buttons` |
| `panels[].placeholder` | `Choose a category...` | Dropdown placeholder |
| `panels[].categories[].id` | – | Category ID (for `/ticket transfer`) |
| `panels[].categories[].label` | – | Category name |
| `panels[].categories[].emoji` | `""` | Emoji |
| `panels[].categories[].description` | `""` | Description in the dropdown |
| `panels[].categories[].parentChannelId` | – | Ticket category: Discord category under which ticket channels are created (required) |
| `panels[].categories[].staffRoleIds` | `[]` | **Team-Rollen** (team roles): see the ticket, may claim, transfer, close. The dashboard checks newly entered roles like a role grant (below your highest role, no staff permissions except for administrators) |
| `panels[].categories[].pingRoleIds` | `[]` | **Rollen anpingen** (roles pinged) on open. You may only add a non-mentionable role (or @everyone) if you have "Mention @everyone" |
| `panels[].categories[].maxOpenPerUser` | `1` | Open tickets per person, `0` = unlimited |
| `panels[].categories[].claimable` | `true` | **Übernehmen möglich** (claiming possible) – a team member can claim the ticket; everyone then sees who is in charge |
| `panels[].categories[].welcomeMessage` | greeting text | Greeting in the ticket, placeholders such as `%user_mention%` |
| `panels[].categories[].autoCloseAfterHours` | `0` | Close after inactivity (hours), `0` = never |
| `panels[].categories[].form.enabled` | `true` | Form before opening |
| `panels[].categories[].form.title` | `Open Ticket` | Form title (max. 45 characters) |
| `panels[].categories[].form.fields[].id` | – | Field ID |
| `panels[].categories[].form.fields[].label` | – | Label (max. 45 characters) |
| `panels[].categories[].form.fields[].style` | `paragraph` | `short` (single line) or `paragraph` (multi-line) |
| `panels[].categories[].form.fields[].required` | `true` | Required field |
| `panels[].categories[].form.fields[].placeholder` | – | Placeholder text |
| `panels[].categories[].form.fields[].minLength` | – | Minimum length (characters) |
| `panels[].categories[].form.fields[].maxLength` | – | Maximum length (characters) |

Limits: max. 25 categories per panel, max. 5 form fields per category.

> Example: `ticket-{user}-{id}` → `ticket-sven-0042`. The channel name only knows `{user}` and `{id}` – since 2.2.0 the dashboard help text says so too.

## Dashboard – Manage → Tickets

- **List** with filter (All/Open/Closed) and search by number, name, ID or close reason.
- **Detail**: creator, category, status, "claimed by", close reason, rating, form answers and **show transcript** (for tickets closed since version 2.1.0).
- **Actions** on open tickets: claim / release (only with a team role of the category), close (with transcript), add / remove member.
- **Ticket-Panels → Neu posten** (ticket panels → repost): posts a panel into its channel again, e.g. after it was deleted or after changed settings – like `/tickets setup-panel`. You need the **Tickets** area and "Manage Server"; disabled panels cannot be posted. (In 2.1.0 this button returned a permission error for everyone; it works since 2.1.1.)

Area permissions for "Tickets" are set under [dashboard access](Dashboard-EN).

## Examples

### Scenario: two categories with separate teams

```yaml
panels:
  - id: support
    channelId: "0"            # → channels.support
    layout: buttons
    embed:
      title: "🎫 Support"
      description: "Pick your topic."
    categories:
      - id: tech
        label: Tech
        emoji: "🛠️"
        parentChannelId: "123456789012345678"
        staffRoleIds: ["234567890123456789"]
        maxOpenPerUser: 1
        autoCloseAfterHours: 72
        form:
          enabled: true
          title: Technical question
          fields:
            - id: problem
              label: What exactly is broken?
              style: paragraph
              minLength: 10
      - id: application
        label: Application
        parentChannelId: "345678901234567890"
        staffRoleIds: ["456789012345678901"]
        claimable: false
        form:
          enabled: false
```

Then run `/tickets reload` and `/tickets setup-panel panel-id:support`.

### Scenario: ticket ended up in the wrong category

A team member types `/ticket transfer category:application` in the ticket. Grumpy moves the channel under the new Discord category and sets permissions for the new team roles.

### Scenario: ticket closed by mistake

`/tickets history user:@Name` shows the number, `/tickets reopen id:42` creates a new channel, pings the creator and carries over the form answers.

## Troubleshooting

**Panel does not appear** – `panels[].channelId` is `0` and `channels.support` is empty, or the channel is not a text channel. The log says `panel "<id>" has no channelId`. Set the channel, then `/tickets setup-panel`.

**"Category has no parentChannelId"** – Every category needs a Discord category in `parentChannelId`, otherwise no channel can be created.

**Team cannot see or claim the ticket** – Tickets use **only** the category's `staffRoleIds`. `roles.support` from `config.yml` only applies to `/report` buttons, not to tickets.

**Transcript missing** – `transcripts.enabled` is off, or neither `transcriptChannelId` nor `channels.ticket-log` is set/reachable. In the dashboard, transcripts exist only for tickets closed after the update to 2.1.0.

**"You already have an open ticket"** – `maxOpenPerUser` reached. `0` allows any number.

**YAML error after editing** – `/tickets reload` shows the Zod error with its path. Common causes: more than 25 categories, more than 5 form fields, a field label longer than 45 characters.

## See also

- [Help](GrumpyHelp-EN) – quick action "Open ticket"
- [Moderation](GrumpyMod-EN) – `/report` and support roles
- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Configuration](Configuration-EN)
