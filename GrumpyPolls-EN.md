# Polls (`polls`)

> 🇩🇪 [Deutsche Version](GrumpyPolls)

Polls with 2 to 10 answers, voted via buttons. The result updates live in the embed, and a bar chart is attached at the end.

| | |
|---|---|
| Addon toggle | `addons.polls` in `config.yml` |
| Settings | `configs/modules/polls.yml` (dashboard: Modules → Umfragen) |
| Dashboard | yes – Inhalte & Automationen → Inhalte erstellen → tab "Umfragen" |
| Channels/roles from config.yml | none |

## Purpose

- Quick votes in a channel: a question plus up to 10 answers.
- Every answer is a button. One click casts your vote, clicking a different answer changes it, clicking the same answer again withdraws it. One vote per member.
- The embed shows the current standings as text bars and updates on every vote.
- When the poll ends (automatically when time is up, or manually), the buttons are removed and a result chart is attached.

## Setup

### In the dashboard

1. **Modules → Umfragen** (main server only): set **Maximale Dauer (Stunden)** (max duration in hours).
2. **Inhalte & Automationen → Inhalte erstellen → Umfragen**: enter channel, **Frage** (question), **Antworten (2–10)** (answers) and duration, then create.
3. Running polls appear in the list with their vote count and can be closed there with **Beenden** (end).

Creating and ending polls in the dashboard requires the Discord permission "Manage Messages", just like the command.

### Via command

No setup needed – `/poll create` works as soon as the addon is active.

## Commands

| Command | Who | What happens |
|---|---|---|
| `/poll create question option1 option2 [option3 … option10] [channel] [duration]` | "Manage Messages" (and send permission in the target channel) | Posts the poll in the current or given channel. Question max. 256, answers max. 80 characters. `duration` in hours (0–168); 0 or empty = the configured maximum, unlimited if there is no maximum. |
| `/poll end message-id` | "Manage Messages" | Ends the poll immediately (message ID of the poll message) and shows the result. |
| Buttons under the poll | Everyone | Cast, change or withdraw your vote. |

## Settings

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | **Polls active**. |
| `maxDurationHours` | `24` | **Maximum duration (hours)**, 0–168. Longer values are capped; 0 at creation means "maximum". If this is `0`, there is no limit and polls without a duration run until ended. |
| `allowMultiVote` | `false` | **Allow multiple choice**. Currently has no effect – every member has exactly one vote. |

Stored per poll: channel, message, question, answers, end time and status; per vote: the chosen answer.

## Examples

### Scenario: pick a date

```
/poll create question:When should the community event take place?
             option1:Friday 8 pm option2:Saturday 6 pm option3:Sunday 3 pm
             duration:48
```

With `maxDurationHours: 24` the poll still only runs for 24 hours. If you want 48 hours, raise the maximum duration first.

### Scenario: end a poll early

Right-click the poll message → **Copy Message ID** (developer mode required) → `/poll end message-id:<ID>`. In the dashboard, **Beenden** in the list is enough.

## Troubleshooting

**"Too few options"** – Provide at least two non-empty answers.

**Poll runs shorter than requested** – The duration is capped at `maxDurationHours`.

**Poll expired during a restart** – No problem: after startup Grumpy checks all due polls and ends them retroactively (checked every minute).

**`/poll end` can't find the poll** – You copied the ID of a different message, or the poll has already ended.

## See also

- [Suggestions](GrumpySuggestions-EN)
- [Dashboard: Content & Automations](Dashboard-Content-EN)
