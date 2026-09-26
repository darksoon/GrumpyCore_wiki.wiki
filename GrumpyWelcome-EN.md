# Welcome & verification (`welcome`)

> 🇩🇪 [Deutsche Version](GrumpyWelcome)

Greets new members with a banner or embed, says goodbye, protects the server with verification, CAPTCHA and raid protection, announces boosts and gives returning members their roles back (sticky roles).

| | |
|---|---|
| Addon toggle | `addons.welcome` in `config.yml` |
| Settings | `configs/modules/welcome.yml` (dashboard: Modules → Willkommen, with live preview for embeds and banners) |
| Dashboard | yes – Modules → Willkommen |
| Channels/roles from config.yml | `channels.welcome` (welcome, leave, boosts), `channels.verify` (verification panel), `roles.unverified`, `roles.member` |

## Purpose

- **Welcome:** a rendered banner image with avatar or an embed, optionally with a text line (e.g. with a mention).
- **Leave:** a random text, embed or banner when someone leaves.
- **Verification:** new members get the `roles.unverified` role, click the button in the verify channel and solve a CAPTCHA via DM (math question or image). Afterwards `roles.unverified` is removed and `roles.member` is granted.
- **Checks before verification starts:** minimum account age, avatar requirement, blocked username patterns.
- **Raid protection:** if too many members join in a short time, Grumpy locks verification for a while (lockdown) and can kick or ban new joins during that time.
- **Boost announcement:** a message as soon as someone boosts the server.
- **Sticky roles:** members who leave and come back within the time limit get their roles back.

All features only run on the **main server** (`guildId`).

## Setup

### In the dashboard

1. **Channels & roles:** set `welcome` and `verify` as channels, `unverified` and `member` as roles. Every newcomer receives these two roles automatically – so the dashboard checks them like a direct grant by you (below your highest role, no staff permissions, no role with dashboard access).
2. **Modules → Willkommen:** configure welcome type, texts, colours and verification. Embeds show a Discord-like preview, banners a real image preview with your unsaved values.
3. Grumpy posts the verification panel automatically into `channels.verify` on the next start if none exists yet. To post it right away use `/welcome setup-verify`.

![Welcome embed group with live preview](images/dashboard/einstellungen-welcome-embed-en.webp)

*Sample data: Welcome embed group with live preview*

### Via commands

1. Set channels and roles with `/settings channel` or in `config.yml` (see [Settings](GrumpySettings-EN)).
2. `/welcome setup-verify` posts the panel.
3. Toggle individual features with `/welcome toggle`, set the verification log with `/welcome set-channel`. After editing the YAML: `/welcome reload`.

**Important for permissions:** Grumpy's role must be **above** `unverified`, `member` and all sticky roles, and Grumpy needs "Manage Roles". Set channel permissions so that `unverified` only sees the verify channel.

## Commands

Default Discord permission: **Manage Server**. The `preview` commands are only visible to you (ephemeral) and have no extra check; all others are re-checked for "Manage Server" on every run.

| Command | Who may use it | What happens |
|---|---|---|
| `/welcome preview` | Manage Server | Shows you the welcome (banner or embed) as if you had just joined |
| `/welcome preview-leave` | Manage Server | Shows a random leave message with your name |
| `/welcome preview-verify` | Manage Server | Shows the verification panel with its button without posting it |
| `/welcome preview-captcha` | Manage Server | Shows a sample image CAPTCHA with its solution (image mode only) |
| `/welcome setup-verify` | Manage Server | Posts the verification panel into `channels.verify` |
| `/welcome force-verify user` | Manage Server | Verifies a member immediately without CAPTCHA |
| `/welcome reset user` | Manage Server | Resets a member's running CAPTCHA session and cooldown |
| `/welcome clear-lockdown` | Manage Server | Ends a raid lockdown early |
| `/welcome set-channel feature channel` | Manage Server | Sets the verification log (`feature: Verify log` → `verification.logChannelId`) |
| `/welcome toggle feature enabled` | Manage Server | Turns welcome (`join`), leave (`leave`) or verification (`verification`) on/off |
| `/welcome show` | Manage Server | Shows a summary of the current settings |
| `/welcome reload` | Manage Server | Reloads `welcome.yml` |

## Settings

File `configs/modules/welcome.yml`. Defaults = the template Grumpy creates on first start.

| Key | Default | Meaning |
|---|---|---|
| `join.enabled` | `true` | Welcome active |
| `join.mode` | `banner` | Welcome type: `banner` (image) or `embed` |
| `join.contentMessage` | `%user_mention% Willkommen auf **%guild_name%**!` | **Accompanying text** (accompanying text) – plain text above the embed/banner; only here does a mention (`%user_mention%`) actually ping. Placeholders see below |
| `join.embed` | title "Welcome to %guild_name%!" … | Embed: title, description, colour, images, author, footer, fields, timestamp – see [Configuration](Configuration-EN#embed-fields) |
| `join.banner.backgroundColor` | `#1a1a2e` | Banner background |
| `join.banner.accentColor` | `#ff6b35` | Banner accent |
| `join.banner.textColor` | `#ffffff` | Banner text colour |
| `join.banner.backgroundUrl` | `""` | Banner background image (URL): direct `https://` link to a public image (PNG/JPG/WebP, max. 4 MB and 4096 × 4096 pixels, recommended 1024 × 450). Empty = solid background |
| `join.banner.label` | `· WELCOME ·` | Banner heading |
| `leave.enabled` | `true` | Leave message active |
| `leave.mode` | `banner` | Leave type: `text`, `embed` or `banner` |
| `leave.messages` | three texts | Leave texts – one is picked at random (alone in `text` mode, otherwise as accompanying text). `%user_name%` inserts the name; mentions go nowhere since the person has left |
| `leave.embed` | title "Auf Wiedersehen 👋" … | Embed (`embed` mode) – see [Configuration](Configuration-EN#embed-fields) |
| `leave.banner.backgroundColor` | `#2a1a1a` | Banner background |
| `leave.banner.accentColor` | `#ed4245` | Banner accent |
| `leave.banner.textColor` | `#ffffff` | Banner text colour |
| `leave.banner.backgroundUrl` | `""` | Banner background image (URL), same rules as for the welcome banner |
| `leave.banner.label` | `· GOODBYE ·` | Banner heading |
| `leave.banner.subText` | `Auf Wiedersehen!` | Banner subtitle |
| `verification.enabled` | `true` | Verification active |
| `verification.logChannelId` | `"0"` | Verification log – channel for all verification events (`0` = off) |
| `verification.captcha.type` | `image` | CAPTCHA type: `math` (arithmetic question) or `image` (distorted image) |
| `verification.captcha.timeoutSeconds` | `300` | Time to solve (seconds), 30–3600 |
| `verification.captcha.maxAttempts` | `3` | Attempts, 1–10 |
| `verification.captcha.sessionCooldownSeconds` | `60` | Wait time after a failure (seconds) |
| `verification.protection.minAccountAgeDays` | `7` | Minimum account age (days); `0` = off |
| `verification.protection.requireAvatar` | `false` | Require a profile picture |
| `verification.protection.blockedUsernamePatterns` | `[]` | **Blocked name patterns** (blocked username patterns) as wildcard patterns (no regular expressions): `*` = any number of characters, `?` = exactly one, case-insensitive. Without wildcards the rule is "name contains the text". |
| `verification.protection.raid.enabled` | `true` | Raid protection active |
| `verification.protection.raid.joinThreshold` | `5` | Joins until alarm |
| `verification.protection.raid.windowSeconds` | `30` | Time window (seconds) |
| `verification.protection.raid.lockdownSeconds` | `600` | Lockdown duration (seconds) |
| `verification.protection.raid.onJoinDuringLockdown` | `nothing` | Join during lockdown: `nothing`, `kick` or `ban` |
| `verification.panel.embed` | title "✅ Verifizierung" … | Embed of the verification panel – see [Configuration](Configuration-EN#embed-fields) |
| `verification.panel.buttonLabel` | `Regeln akzeptieren & Verifizieren` | Button text |
| `verification.panel.buttonStyle` | `Primary` | Button colour: `Primary`, `Secondary`, `Success`, `Danger` |
| `verification.panel.buttonEmoji` | `📜` | Button emoji |
| `verification.failAction` | `kick` | On failure (all attempts used): `kick`, `ban` or `nothing` |
| `boost.enabled` | `true` | Boost announcement active (channel: `channels.welcome`) |
| `boost.embed` | title "💜 Neuer Boost!" … | Embed of the boost announcement – see [Configuration](Configuration-EN#embed-fields) |
| `stickyRoles.enabled` | `true` | Sticky roles active |
| `stickyRoles.maxAgeDays` | `30` | Remember for (days) – how long roles stay saved after leaving |

### Placeholders

In texts and embeds Grumpy replaces: `%user%`, `%user_name%`, `%user_tag%` (username), `%user_mention%` (mention), `%user_id%`, `%user_avatar%`, `%user_created_date%`, `%member_joined_date%`, `%member_nickname%`, `%guild_name%`, `%guild_id%`, `%guild_icon%`, `%guild_members%`, `%guild_owner_id%`, `%guild_created_date%`, `%now_date%`, `%now_relative%`.

Welcome posts only mention users – `@everyone`, `@here` and roles are never triggered, even if they appear in the text.

### Verification flow

1. Join: the raid counter ticks. During a lockdown `onJoinDuringLockdown` may apply.
2. Sticky roles are restored (if any). A member who gets `roles.member` back does not receive `unverified`.
3. Otherwise Grumpy grants `roles.unverified` and posts the welcome.
4. Button click: rejected during a lockdown. Then Grumpy checks account age, avatar and name patterns – anyone who fails gets a notice but no punishment.
5. CAPTCHA via DM. Correct → `unverified` removed, `member` granted. All attempts wrong → `failAction`.

Every step is written to the verification log, if set.

### Sticky roles

- Grumpy remembers the roles on leave and restores them on return within `maxAgeDays`.
- Never restored: roles above Grumpy, integration-managed roles and roles with dangerous permissions (Administrator, Manage Server/Roles/Channels/Webhooks/Messages, Ban, Kick, Moderate Members, Mention @everyone).
- [Temporary roles](GrumpyTempRoles-EN) that expired in the meantime don't come back.
- A ban wipes the saved roles – after an unban the member starts from scratch.

## Examples

### Scenario: set up an image welcome

1. Dashboard → Modules → Willkommen: set `join.mode` to `banner`, adjust colours and `join.banner.label`, check the preview, save.
2. `/welcome preview` shows you the result with your avatar.

### Scenario: protection against bot waves

- `verification.protection.minAccountAgeDays: 14`, `requireAvatar: true`
- `blockedUsernamePatterns: ["*free*nitro*", "discord?gift*"]` (wildcard patterns, not regex)
- Raid protection: `joinThreshold: 8`, `windowSeconds: 20`, `onJoinDuringLockdown: kick`
- Once the attack is over: `/welcome clear-lockdown`.

### Scenario: a member is stuck in verification

If someone has DMs disabled or used up all attempts: first `/welcome reset user:@Name` (new attempt without waiting). If it still fails: `/welcome force-verify user:@Name`.

### Scenario: temporarily disable verification

`/welcome toggle feature:verification enabled:false` – new members no longer get `unverified`. Turn it back on with `enabled:true`.

## Troubleshooting

**New members don't get the `unverified` role** – Grumpy's role is below `unverified` or it lacks "Manage Roles". Grumpy reports this once in the verification log.

**`unverified`/`member` is never assigned, log says "NOT assigned: dangerous"** – The role has meanwhile gained staff permissions (e.g. Manage Channels, Ban) or grants dashboard access. Grumpy checks this before every automatic grant and never hands such roles to newcomers. Reduce the role's permissions or pick a different role.

**CAPTCHA doesn't arrive** – the member has DMs from server members disabled. Grumpy tells them when they click the button; fix: allow DMs or use `/welcome force-verify`.

**Button reports "raid protection mode"** – a raid lockdown is running. Wait (`lockdownSeconds`) or use `/welcome clear-lockdown`.

**Banner shows boxes instead of characters** – minimal hosts lack fonts for special characters. Use plain characters in `label`/`subText`.

**Background image doesn't appear** – `backgroundUrl` must be a direct `https://` link to a publicly reachable image, at most 4 MB and 4096 × 4096 pixels. `http://`, internal addresses and oversized images are ignored – in the banner as well as in the dashboard preview.

**Username pattern no longer matches** – Since 2.1.1, `blockedUsernamePatterns` are wildcard patterns (`*`, `?`), not regular expressions. Old regex patterns such as `^free.?nitro` are compared literally; the log shows a notice at startup. Rewrite them, e.g. to `free*nitro*`.

**No verify panel in the channel** – `channels.verify` is missing or `verification.enabled` is off. Repost with `/welcome setup-verify`.

**A returning member doesn't get a role back** – the role has dangerous permissions, is above Grumpy, or `stickyRoles.maxAgeDays` has passed.

## See also

- [Moderation](GrumpyMod-EN) – AutoMod, anti-nuke
- [Protection features](Security-EN)
- [Configuration](Configuration-EN) – `channels`, `roles`, embed fields
- [Settings editor in the dashboard](Dashboard-Settings-EN)
