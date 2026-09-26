# First setup

> 🇩🇪 [Deutsche Version](First-Setup)

This page takes you from an empty Discord Developer Portal to Grumpy running on your server. You should have [installed](Installation-EN) Grumpy first.

> **Easier:** the [setup wizard](Setup-Wizard-EN) does steps 1–3 in your browser – check the token, enable intents, invite, pick the server, set up the dashboard. This page describes the manual way and what is behind it.

## 1. Create the Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**, pick a name.
2. Open **Bot** on the left.
3. **Reset Token** → copy the token and keep it safe. The token goes into `configs/config.yml` (`token`) or the environment variable `DISCORD_TOKEN` – never into Git or a chat.
4. Turn **Public Bot** off if only you should be able to invite the bot.
5. Under **Privileged Gateway Intents** enable:

| Intent | Why |
|---|---|
| **Server Members Intent** | welcome, verification, sticky roles, invites, levels, dashboard permission checks |
| **Message Content Intent** | auto-mod, triggers, message XP, the news DM flow |

Grumpy does not need the **Presence Intent**.

Grumpy connects with these gateway intents: `Guilds`, `GuildMessages`, `GuildMembers`, `GuildModeration`, `GuildVoiceStates`, `GuildMessageReactions`, `GuildInvites`, `GuildWebhooks`, `GuildIntegrations`, `DirectMessages`, `MessageContent`. If a privileged intent is not enabled in the portal, Discord closes the connection with code 4014 and Grumpy exits (see [troubleshooting](Troubleshooting-EN)).

## 2. Invite the bot

Under **OAuth2 → URL Generator** select the scopes **`bot`** and **`applications.commands`**.

The easiest is to give the bot **Administrator**. If you prefer individual permissions, Grumpy needs, depending on the modules you use:

| Permission | Used for |
|---|---|
| View Channels, Send Messages, Embed Links, Attach Files, Read Message History, Add Reactions | basics, embeds, image cards, transcripts |
| Manage Messages | auto-mod, `/mod purge`, starboard, cleaning up panels |
| Manage Roles | verification, level rewards, self-assignable roles, temporary roles, birthday role |
| Manage Channels | tickets, own voice channels, server counters, `/mod slowmode`, `/mod nuke` |
| Moderate Members (timeout), Kick Members, Ban Members | moderation, escalation, raid protection |
| Manage Server | invite tracking (reading the invite list) |
| View Audit Log | sticky roles (detecting kicks/bans) |
| Create Public Threads | discussion threads for suggestions |
| Connect, Speak, Move Members | radio and own voice channels |

The bot's role must be **above** every role it should assign or remove.

Additionally for the [dashboard](Dashboard-EN): add `<publicUrl>/auth/callback` under **OAuth2 → Redirects** and copy the **Client Secret**.

## 3. Minimal configuration

On the very first start without `configs/config.yml`, Grumpy writes a template and **exits on purpose** (exit code 0, so Pelican/Docker do not end up in a restart loop). Pelican users already get the file from the installer.

The minimum is:

```yaml
token: "YOUR_BOT_TOKEN"        # or env DISCORD_TOKEN
guildId: "123456789012345678"  # or env GUILD_ID – your main server
language: "en"                 # de | en
```

Copy IDs in Discord with **Developer Mode** enabled (Settings → Advanced) via right-click → *Copy ID*.

Then fill in the channels and roles you want to use, e.g.:

```yaml
channels:
  welcome: "…"     # welcome and goodbye
  verify: "…"      # verification button
  mod-log: "…"     # mod log and server audit
  support: "…"     # ticket panel
  help: "…"        # help hub
roles:
  unverified: "…"  # on join, until verified
  member: "…"      # after verification
```

All keys are explained in the [configuration](Configuration-EN). Turn off modules you don't need under `addons:`.

## 4. Second start

At startup the following happens:

1. **Auto-heal** adds missing toggles and channel placeholders to `config.yml`.
2. Every module with its own settings creates `configs/modules/<module>.yml` with defaults.
3. Slash commands are registered **only for the server in `guildId`** – they appear immediately, without Discord's cache.
4. Panels are posted automatically once their channel is set and none exists yet:
   - verification panel in `channels.verify` (if verification is enabled in `welcome.yml`),
   - ticket panels (channel from `tickets.yml`, otherwise `channels.support`),
   - help hub in `channels.help`,
   - passive radio in `channels.radio` or `music.yml`, if enabled.
5. The console shows the table **"GrumpyCore — Setup Status"** with ✅/❌ for channels, roles and panels.
6. The line `Grumpy Bot is ready.` means everything is running.

If a posted panel gets deleted, Grumpy restores it on the next start. Manually you can use `/welcome setup-verify`, `/tickets setup-panel` and `/help redeploy`.

## 5. First steps in Discord

| Command | Purpose |
|---|---|
| `/ping` | Is the bot alive? Shows the latency. |
| `/botstatus` | Latency, uptime, memory, active modules and key figures |
| `/settings show` | Current module toggles and channels |
| `/settings channel` | Set a central channel without opening the file |
| `/welcome preview` | Test the welcome message |
| `/help show` | Overview of the commands |

Much of this is more convenient in the [dashboard](Dashboard-EN). For that, fill in the `dashboard:` block in the [configuration](Configuration-EN).

## Checklist

- [ ] Token and `guildId` set
- [ ] Server Members and Message Content intents enabled
- [ ] Bot invited with `bot` + `applications.commands`, bot role high enough
- [ ] Important channels and roles filled in, unused modules turned off under `addons:`
- [ ] Setup status in the console checked
- [ ] Optional: dashboard, error webhook (`errorWebhook`), file logging

## See also

- [Configuration](Configuration-EN)
- [Command reference](Command-Reference-EN)
- [Permission model](Permissions-EN)
- [Troubleshooting](Troubleshooting-EN)
