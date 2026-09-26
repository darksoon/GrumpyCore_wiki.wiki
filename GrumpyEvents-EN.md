# Events (`events`)

> 🇩🇪 [Deutsche Version](GrumpyEvents)

Plan events with RSVPs via buttons. At the start, Grumpy pings everyone who said yes.

| | |
|---|---|
| Addon toggle | `addons.events` in `config.yml` |
| Settings | no YAML, everything is stored in the database |
| Dashboard | yes – Inhalte & Automationen → Inhalte erstellen → tab "Events" (create, edit, cancel) |
| Channels/roles from config.yml | none |

## Purpose

- An event embed with title, description, start time, host and participant list.
- Three buttons: ✅ **Yes**, ❔ **Maybe**, ❌ **No**. The lists in the embed update immediately.
- Optional cap on yes-RSVPs – once reached, further yes-RSVPs are blocked.
- At start time the buttons are disabled and everyone who said yes is pinged in the channel (split across several messages if there are more than 100).

The start check runs every minute. Events can be scheduled at most 366 days ahead.

## Setup

### In the dashboard

**Inhalte & Automationen → Inhalte erstellen → Events**:

- **Neues Event** (new event): enter channel, **Titel** (title), **Beschreibung** (description), **Beginn** (start date and time) and **Max. Teilnehmer (0 = unbegrenzt)** (max participants), then create.
- **Bearbeiten** (edit): change title, description, start time and participant cap afterwards – the embed is updated.
- **Absagen** (cancel): the event is deleted and its message removed.

You need edit rights for the dashboard area "Inhalte erstellen".

### Via command

No setup needed – run `/event create` in the desired channel.

## Commands

| Command | Who | What happens |
|---|---|---|
| `/event create title in [description] [max-participants] [channel]` | "Manage Server" (and send permission in the target channel) | Creates the event. `in` = time until start, e.g. `2h`, `3d`, `1d12h` (plain number = minutes). Title max. 256, description max. 1000 characters. `max-participants` 1–1000, empty = unlimited. |
| `/event list` | "Manage Server" (default permission) | Lists upcoming events with number, channel and start time (ephemeral). |
| `/event cancel id` | Event host or "Manage Server" | Cancels the event and deletes its message. `id` via autocomplete. |
| Yes / Maybe / No buttons | Everyone | Set or change your own answer. |

"Manage Server" is the command's default permission; you can adjust it under **Server Settings → Integrations**. `/event create` additionally checks the permission itself.

## Settings

The module has no YAML. Per event Grumpy stores:

| Field | Meaning |
|---|---|
| Number | Running ID (`#3`) |
| Title / description | Embed content |
| Channel / message | Where the event is posted |
| Host | Who created the event (may cancel it) |
| Start | Start time |
| Max participants | 0 = unlimited |
| Started | Whether the start ping has been sent |
| Answers | Per member: yes, maybe or no |

## Examples

### Scenario: game night in three days

```
/event create title:Among Us night in:3d description:Meet in the "Lobby" voice channel max-participants:10
```

The first ten yes-RSVPs get a spot; after that the yes button is blocked for other members. At the start Grumpy pings all ten.

### Scenario: postpone an event

In the dashboard under **Inhalte erstellen → Events**, click **Bearbeiten** on the event and change **Beginn**. This isn't possible via command – you'd have to cancel and recreate (losing the answers).

## Troubleshooting

**"Invalid duration"** – `in` is a time span from now (`2h`, `1d12h`), not a date. For a fixed date use the dashboard.

**"Event is full"** – The participant cap has been reached. Raise it in the dashboard.

**Nobody was pinged at the start** – There were no yes-RSVPs, or Grumpy can no longer send messages in the channel.

**Member can't use `/event cancel`** – Only the host or members with "Manage Server" may cancel; the command must also be enabled for the member in the integrations settings.

## See also

- [Giveaways](GrumpyGiveaways-EN)
- [Announcements](GrumpyAnnouncements-EN)
- [Dashboard: Content & Automations](Dashboard-Content-EN)
