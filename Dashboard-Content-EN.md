# Dashboard: Content & automations

> 🇩🇪 [Deutsche Version](Dashboard-Content)

The menu group **Content & Automations** (content & automations) bundles everything Grumpy posts or does automatically. These pages exist on **every** server; data is kept separate per server.

| Menu item | Area (dashboard access) | Modules |
|---|---|---|
| Inhalte erstellen (create content) | Inhalte erstellen | [Embed builder](GrumpyEmbed-EN), [Announcements](GrumpyAnnouncements-EN), [Events](GrumpyEvents-EN), [Polls](GrumpyPolls-EN) |
| Self-assignable roles (self-assignable roles) | Reaktionsrollen | [Self-assignable roles](GrumpyReactionRoles-EN) |
| Befehle & Trigger (commands & triggers) | Commands and triggers | [Custom commands](GrumpyCommands-EN), [Triggers](GrumpyTriggers-EN) |
| Feeds | Feeds | [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN), [Twitch](GrumpyTwitch-EN) |
| Server Counters (server counters) | Counters | [Server stats](GrumpyServerstats-EN) |

## General rules

- **Same rules as the command.** Grumpy checks your real Discord permissions, exactly like the slash command.
- **Target channel:** text or announcement channels only. Grumpy needs "View Channel", "Send Messages" and (for embeds) "Embed Links" there – **and you yourself** must be allowed to write there. Otherwise you get e.g. "You are not allowed to post in this channel yourself." (you may not write in this channel).
- **Ping roles:** you may only set a non-mentionable role or @everyone as ping role if you have "Mention @everyone". This also applies when **editing**: if you only change the channel or text of an announcement or feed, Grumpy checks the ping role already stored against your permissions.
- **Disabled modules:** entries can be viewed and edited but only take effect once the module is switched on again under "Modules". New feeds, announcements, events, polls, counters and giveaways cannot be created while the module is off.
- Every change is recorded in the [audit log](Dashboard-Audit-Log-EN).

## Create content

"Send embeds, schedule announcements, start events and polls." The page has four tabs.

### Embed senden (send embed)

Build an embed with **Title** (title), **Description** (description), **Color** (colour), **Title link** (title link), **Image URL** (image URL), **Thumbnail URL** (thumbnail URL), **Footer** (footer), **Author** (author), **Fields** (fields: name, value, "nebeneinander" = inline) and **Show timestamp** (show timestamp). A preview is shown on the right. **Send** (send) posts it to the chosen channel. The same checks apply as for `/embed` ([Embed builder](GrumpyEmbed-EN)).

![“Create content” → send embed, with preview](images/dashboard/erstellen-embed-en.webp)

*Sample data: “Create content” → send embed, with preview*

### Announcements (announcements)

**New announcement** (new announcement): channel, text (up to 1800 characters), optional ping role, time and **Repeat** (repeat: einmalig/once, daily/daily, weekly/weekly, monatlich/monthly). Scheduled announcements can be edited or cancelled (**Cancel**). See [Announcements](GrumpyAnnouncements-EN).

### Events

**New event** (new event): channel, title, description, **Start** (start), **Max. participants (0 = unlimited)** (max participants, 0 = unlimited). The list shows the sign-ups. **Cancel event** (cancel) deletes the event message. See [Events](GrumpyEvents-EN).

### Umfragen (polls)

**New poll** (new poll): channel, question, 2–10 answers, duration in hours (0 = maximum from the poll settings, or unlimited). Running polls can be ended (**End**). Creating and ending polls requires "Manage Messages". See [Polls](GrumpyPolls-EN).

> Giveaways are started under **Manage → Giveaways**, see [Members & moderation](Dashboard-Members-EN#giveaways).

## Self-assignable roles

"Members pick their own roles via buttons or select menus." (members pick their roles via buttons or select menus)

![Self-assignable roles: panel with a button group and a select-menu group](images/dashboard/reaction-roles-en.webp)

*Sample data: Self-assignable roles: panel with a button group and a select-menu group*

1. **New panel** (new panel): channel, title, description, colour.
2. **Add group** (add group): display **Buttons** or **Select menu** (select menu), heading, **Max. selections (0 = unlimited)** (max selections), **Required role** (required role – only members with it may choose), menu placeholder.
3. **Add role** (add role): role, label, emoji, description (select menu only), button colour (blue, grey, green, red).
4. Adjust the order with **Nach oben/Nach unten** (up/down).
5. **Post** (post) sends the panel to the channel. After later changes use **Update** (update). If you changed the channel, the panel shows "Channel changed – please post the panel again." (channel changed – please re-post).

Editing requires "Manage Roles". Without it you can only view the panels. Roles with dangerous permissions or roles above your highest role are rejected. See [Self-assignable roles](GrumpyReactionRoles-EN).

## Commands & triggers

"Custom /cmd commands and automatic replies to keywords." (own /cmd commands and automatic replies to keywords)

![Custom commands with text, embed and role-toggle commands](images/dashboard/befehle-trigger-en.webp)

*Sample data: Custom commands with text, embed and role-toggle commands*

### Tab "Custom commands" (custom commands)

**New command** (new command) with:

| Field | Meaning |
|---|---|
| Name (a–z, 0–9, _ -) | called as `/cmd <name>`, max. 32 characters |
| Art (type) | **Text**, **Embed (JSON)** or **Role toggle** (role toggle) – cannot be changed after creation |
| Antwort (response) | text, embed JSON or the role that is toggled |
| Beschreibung (description) | short explanation (max. 100 characters) |
| Only for these roles (empty = everyone) | who may use the command (empty = everyone) |

Only members with "Manage Roles" may create a **Role toggle** command. The role must not have dangerous permissions, must not grant dashboard access and must be below Grumpy's and your highest role. The list shows how often a command was used. See [Custom commands](GrumpyCommands-EN).

### Tab "Text-Trigger"

**New trigger** (new trigger): keyword, **Trigger on** (trigger on) "genau diesem Text" (exactly this text) or "text contains keyword" (text contains keyword), **Response type** (response type) text or embed (JSON: title, description, color), response. At most 50 triggers per server ("x von 50 Triggern"). See [Triggers](GrumpyTriggers-EN).

## Feeds

"Automatically post new articles, videos and livestreams." (post new articles, videos and live streams automatically)

![Feeds for RSS, YouTube and Twitch](images/dashboard/feeds-en.webp)

*Sample data: Feeds for RSS, YouTube and Twitch*

| Kind | Input |
|---|---|
| RSS / Atom | feed URL, channel, ping role |
| YouTube | YouTube channel ID (UC…) or channel link, display name, channel, ping role |
| Twitch | Twitch name or link, channel, ping role |

Existing feeds can be edited (channel, ping role, display name) or deleted. The list shows failures, whether a feed is **paused** (paused) and, for Twitch, whether the channel is **LIVE** right now.

Twitch requires `twitchClientId` and `twitchClientSecret` in the [configuration](Configuration-EN). If they are missing, the entry is still saved, with a note that live detection only starts once they are set.

"Check feed now" is only available as a command. Details: [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN), [Twitch](GrumpyTwitch-EN).

## Server counters

"Channel names as live counters (e.g. members or Minecraft players). Updated every 10 minutes." (channel names as live counters, updated every 10 minutes)

![Server counters for members and Minecraft players](images/dashboard/zaehler-en.webp)

*Sample data: Server counters for members and Minecraft players*

**Attach counter** (attach counter): pick a voice or text channel, then **What to count?** (what is counted?) and the **Vorlage** (template; `{count}` is replaced, max. 90 characters).

| Type | Default template |
|---|---|
| Mitglieder gesamt (all members) | `👥 Members: {count}` |
| Menschen (ohne Bots) (humans) | `🙋 Humans: {count}` |
| Bots | `🤖 Bots: {count}` |
| Server-Boosts | `💎 Boosts: {count}` |
| Minecraft-Spieler (alle Server) (Minecraft players) | `🎮 Minecraft: {count} online` |

Grumpy needs "Manage Channels" in that channel, otherwise you see "Grumpy braucht in diesem Kanal “Manage Channels”." Because counters rename channels, **you** also need "Manage Channels" to attach, change and remove them (when attaching, in the chosen channel); otherwise: "Counters rename channels — that needs “Manage Channels”." New counters show "First rename happens on the next run." (first rename follows with the next run). See [Server stats](GrumpyServerstats-EN).

## See also

- [Members & moderation](Dashboard-Members-EN)
- [Dashboard – getting in & access](Dashboard-EN)
