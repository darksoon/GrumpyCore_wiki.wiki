# Radio (`music`)

> 🇩🇪 [Deutsche Version](GrumpyMusic)

Grumpy plays internet radio (Icecast/SHOUTcast streams) in a voice channel – either on demand via `/radio start` or as **permanent radio** that stays in one channel. The current station is shown as the voice channel's status.

| | |
|---|---|
| Addon toggle | `addons.music` in `config.yml` |
| Settings | `configs/modules/music.yml` (dashboard: Modules → Radio) |
| Dashboard | yes – Members & moderation → Radio (now playing, switch station, permanent radio, custom stations) |
| Channels/roles from config.yml | `channels.radio` (fallback for the permanent radio channel) |

## Purpose

- **Listen to music together** in a voice channel, without a queue-based music bot.
- **Background music** in a lounge that runs on its own.

There are two modes:

| Mode | Start | Behaviour when the channel is empty |
|---|---|---|
| **Started via /radio** (interactive) | `/radio start` from a voice channel | Grumpy leaves the channel after `autoLeaveSeconds`. |
| **Permanent radio** (passive) | `/radio passive enable` or the dashboard | Grumpy stays in the channel and pauses (`passive.pauseWhenEmpty`); as soon as someone joins, it continues. |

Grumpy can only play in **one** channel per server at a time.

**Reconnecting:** if the stream drops or Grumpy loses the voice connection, it restarts the permanent radio itself – with increasing delays (5 s, 15 s, 1 min, 5 min, then every 10 min) until it succeeds. After a bot restart the permanent radio starts again automatically.

**Channel status:** Grumpy sets the voice channel's status to the current station. This needs the "Set Voice Channel Status" permission; without it the radio still plays.

## Setup

### In the dashboard

1. **Modules → Radio**: set default volume and auto-leave; the stations (presets) are listed here too. Editable on the main server only.
2. The easiest way to add **custom stations** is **Members & moderation → Radio → Sender** (stations) – with a form and **Stream testen** (test stream) (details: [Dashboard: members & moderation](Dashboard-Members-EN#custom-stations)). New stations are immediately available in `/radio start`, `/radio list`, the permanent radio and the station switch.
3. **Members & moderation → Radio**: see what's playing (station, channel, listeners, state), **switch station** or **set up & start** / **turn off** the **permanent radio** with voice channel and station. Controlling it there requires "Manage Server". When you **switch station**, Grumpy checks the new station first (address resolves, no internal target, server responds, audio arrives). If it is not reachable, the current station keeps playing and you get a notice such as "**TechnoBase.FM** is not reachable right now: the stream address no longer exists (station discontinued or moved?). The current station keeps playing."

![Radio: current station, permanent radio and station list](images/dashboard/radio.webp)

*Sample data: Radio: current station, permanent radio and station list*

![Editing a station with a successful “Stream testen” (test stream)](images/dashboard/radio-sender-test.webp)

*Sample data: Editing a station with a successful “Stream testen” (test stream)*

*Starting* an interactive radio only works via `/radio start`, because Grumpy needs your current voice channel for that.

### Via commands

- Interactive: join a voice channel and run `/radio start station:technobase`.
- Permanent radio: `/radio passive enable channel:#lounge station:technobase`. The setting is saved in `music.yml` and survives restarts.

> Grumpy needs "View Channel", "Connect" and "Speak" in the voice channel. Stage channels are not supported.

## Commands

| Command | Who may | What happens |
|---|---|---|
| `/radio start station` | Everyone (in a voice channel) | Starts the station in your voice channel. If Grumpy is already playing in another channel, only "Manage Server" may pull it over. |
| `/radio stop` | Listeners in the same channel or Manage Server | Stops the radio. The **permanent radio** can only be stopped with "Manage Server". |
| `/radio info` | Everyone | Shows the current station. |
| `/radio list` | Everyone | Lists all stations with ID and description. |
| `/radio reload` | Manage Server | Re-reads `music.yml`. |
| `/radio passive enable channel station` | Manage Server | Sets up the permanent radio in a voice channel, saves it in `music.yml` and starts it. A running interactive session is ended. |
| `/radio passive disable` | Manage Server | Turns the permanent radio off (also in `music.yml`). |
| `/radio passive status` | Manage Server | Shows whether the permanent radio is active, its state (playing, paused, buffering, idle), channel, station and pause behaviour. |

Pick the station ID via autocomplete.

## Settings

File: `configs/modules/music.yml`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Radio active. |
| `autoLeaveSeconds` | `60` | Leave when empty after (seconds), 10–3600. Interactive radio only; the permanent radio pauses instead. |
| `defaultVolume` | `80` | Default volume, 0–200 (100 = original). |
| `presets[].id` | – | Station ID for `/radio start`, max. 32 characters, lower-cased, must be unique. |
| `presets[].label` | – | Station name (display). |
| `presets[].url` | – | **Stream-URL**: direct audio link (Icecast/SHOUTcast, `http(s)://`), not a web page. The dashboard checks new or changed URLs on save: no credentials, no internal or unresolvable addresses. It's easier on the radio page with "Sender hinzufügen" (add station) and the stream test. |
| `presets[].description` | `""` | Short description, max. 100 characters. |
| `presets[].color` | `#5865F2` | Embed colour, `#RRGGBB`. |
| `passive.enabled` | `false` | Permanent radio active. |
| `passive.channelId` | `"0"` | Voice channel for the permanent radio. `0` = `channels.radio` from `config.yml`. |
| `passive.stationId` | `technobase` | Station (preset ID) for the permanent radio. |
| `passive.pauseWhenEmpty` | `true` | Pause when nobody is listening. Off = the stream keeps running. |

At least one station must be configured. Four stations ship by default:

| ID | Station | Style |
|---|---|---|
| `technobase` | TechnoBase.FM | Hands Up & Dance |
| `hardbase` | HardBase.FM | Hardstyle / Hardcore |
| `housetime` | HouseTime.FM | House |
| `trancebase` | TranceBase.FM | Trance |

Since 2.2.1, ClubTime.FM, CoreTime.FM and ReplayFM are no longer in the template – their stream addresses no longer exist or now belong to third parties. If they are still in an older `music.yml`, they stay there until you remove them (easiest on the radio page with the bin icon).

## Examples

### Scenario: adding your own station

```yaml
presets:
  - id: lofi
    label: "Lo-Fi Radio"
    url: "https://example.com/stream.mp3"
    description: "For studying and chilling"
    color: "#8E7CC3"
```

Then `/radio reload` or save in the dashboard – the station appears in `/radio list`. Without YAML: in the dashboard under **Members & moderation → Radio → Sender hinzufügen** (add station) enter name, stream URL and description, click **Stream testen** (test stream), save.

### Scenario: lounge with permanent radio

```
/radio passive enable channel:#🎵-lounge station:housetime
```

Grumpy sits in the lounge permanently, pauses when it's empty and continues as soon as someone joins.

### Scenario: party night

Everyone is in the "Party" channel: `/radio start station:hardbase`. Once everyone has left, Grumpy leaves the channel after 60 seconds.

## Troubleshooting

**"You must be in a voice channel"** – run `/radio start` only while you are in a voice channel.

**"Bot is already active in …"** – Grumpy is playing elsewhere. Join that channel, or someone with "Manage Server" pulls it over or turns the permanent radio off.

**Only an admin can stop the permanent radio** – intentional, so single listeners can't turn it off.

**No sound / stream ends immediately** – check the stream URL (a direct audio stream, not a web page). Grumpy needs "Connect" and "Speak". In the dashboard, **Stream testen** (test stream) helps.

**"Station not reachable – the stream address no longer exists"** – The station was discontinued or moved; its address no longer resolves. On a station switch the current station keeps playing. Fix: in the dashboard under **Radio → Sender** (stations) change the URL (look up the new address at the station, **Stream testen**) or delete the station. Other reasons in the notice: "the address points to an internal target and is blocked", "the stream server returned an error", "the address does not serve an audio stream" (e.g. the domain was sold to a third party and now shows a web page), "the stream server is not responding".

**Channel status shows nothing** – Grumpy lacks "Set Voice Channel Status". The radio still plays.

**"Could not write music.yml"** – the bot has no write access to `configs/modules/`.

## See also

- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Voice channels](GrumpyVoice-EN)
- [Configuration](Configuration-EN)
- [Command reference](Command-Reference-EN)
