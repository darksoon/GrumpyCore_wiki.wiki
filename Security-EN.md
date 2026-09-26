# Protection features

> 🇩🇪 [Deutsche Version](Security)

What Grumpy does to protect your server – and itself. Who may do what is described in the [permission model](Permissions-EN).

## At a glance

| Protection | Against | Where to configure |
|---|---|---|
| Anti-phishing | fake Nitro, fake Discord/Steam pages, known malicious links | [Moderation](GrumpyMod-EN) → `autoMod.antiPhishing` |
| AutoMod | spam, mention floods, advertising, caps, repeats, word filter | [Moderation](GrumpyMod-EN) → `autoMod` |
| Anti-nuke | mass deletion of channels/roles, mass bans | built in, alert in `channels.alert` |
| Verification & CAPTCHA | bots and throwaway accounts | [Welcome & verification](GrumpyWelcome-EN) |
| Raid protection | join waves | [Welcome & verification](GrumpyWelcome-EN) → `verification.protection.raid` |
| Role safety | privilege escalation via self-assignable roles | built in, see [permission model](Permissions-EN) |
| Mention protection | unwanted `@everyone`/role pings | built in |
| Outgoing request protection | access to internal networks via feed/image/stream URLs | built in |
| Dashboard baseline protection | foreign access, session theft, cross-site requests | built in |
| Gateway watchdog | a "zombie" bot that no longer responds | built in |

## Anti-phishing

- **Built-in detection:** recognises domains pretending to be Discord, Steam or Nitro, as well as suspicious domain endings combined with typical bait words ("free nitro" & co.).
- **URLhaus:** checks links against abuse.ch's public list of active malicious URLs. The list is refreshed locally every hour, no API key required.
- **Custom lists:** `customBlocklist` is always blocked, `allowlist` never treated as phishing. Official Discord and Steam domains are already allowed.
- Anti-phishing runs **before** all other AutoMod filters and also checks **edited** messages – a harmless text that is later edited into a phishing link is caught too.
- Default reaction: delete the message and a 60-minute timeout.

## Anti-nuke

Grumpy follows the Discord audit log and counts per offender within 10 seconds: deleted channels (from 3), deleted roles (from 3) and bans (from 5). When a limit is exceeded:

1. Alert in `channels.alert`, optionally pinging `roles.alert-ping`.
2. The offender's roles are stripped (except for the server owner).

Bans and channel nukes performed through Grumpy's own commands also count for the moderator who triggers them – a compromised staff account can't bypass the protection via the bot.

## Verification, CAPTCHA and raid protection

- New members only see the verify channel until they are verified (role `unverified`, you set up the channel permissions).
- Before the CAPTCHA Grumpy checks account age, avatar and blocked name patterns.
- The CAPTCHA arrives via DM as an arithmetic question or distorted image; after too many failed attempts a kick, ban or nothing follows (configurable).
- During a join wave the server goes into lockdown: verification is paused and new joins can be kicked or banned automatically.

Details: [Welcome & verification](GrumpyWelcome-EN).

## Role safety

- For self-assignable roles, temporary roles and role commands Grumpy checks hierarchy and dangerous permissions before a role can be handed out. Roles with permissions like Administrator, Ban Members or Manage Messages can only be set up by an administrator.
- Sticky roles never restore roles with dangerous permissions and nothing after a ban.
- Mod actions respect the role hierarchy; automatic escalation only goes up to the permissions of the warning moderator.

Details: [Permission model](Permissions-EN).

## Mention protection

- Welcome messages, the mod log, the server audit and many other bot messages never trigger `@everyone`, `@here` or role pings, even if the text contains them.
- Whoever picks a ping role when setting up an announcement or feed must be allowed to ping that role themselves – `@everyone`, `@here` and non-mentionable roles require "Mention @everyone, @here and All Roles".

## Outgoing request protection

When Grumpy fetches addresses someone entered – RSS feeds, radio streams, image previews in the dashboard – the following applies:

- **Public** addresses only. Local, private and reserved networks (e.g. `127.0.0.1`, `10.x`, `192.168.x`, link-local) are rejected.
- The checked IP is pinned for the connection so a DNS trick between check and fetch doesn't work.
- Every redirect is checked again; the number of redirects and the response size are limited.

## Dashboard baseline protection

- **Login via Discord only** (OAuth2, only `identify` and `guilds`, with `state` check). Grumpy stores no Discord token.
- **Session:** random session ID in a signed `httpOnly` cookie (`SameSite=Lax`, `Secure` on HTTPS), valid for 7 days, stored in the database. Logging out ends the session on the server.
- **Permissions fresh on every request:** access and area permissions are checked against Discord on every call, not taken from the session.
- **Cross-site request protection:** changes require a dedicated header and a matching `Origin`.
- **Rate limits** on login and API, plus security headers (Content Security Policy, no embedding in foreign pages, `nosniff`).
- **Secrets stay secret:** fields like API keys, secrets and tokens are only sent to the browser masked. On save the old value is kept unless you enter a new one.
- **Transcripts** are displayed in an isolated frame (sandbox).
- **Global settings** (modules, channels & roles, dashboard access) can only be changed via the main server.
- **Audit:** every change is written to the dashboard audit and posted as an embed in the mod log. See [Audit log](Dashboard-Audit-Log-EN).

Run the dashboard behind a reverse proxy with TLS and don't expose its port directly to the internet. More in [Dashboard](Dashboard-EN) and [Configuration](Configuration-EN).

## More safeguards

- **Gateway watchdog:** if Grumpy has no connection to Discord for five minutes, it exits with a message to the error webhook (`errorWebhook`) and Pelican/Docker restarts it. On fatal errors (e.g. invalid token, missing intents) it exits immediately instead of idling.
- **Robust settings:** a typo in a module YAML only resets the affected field to its default, not the whole module.
- **CSV export:** `/mod modlog-export` neutralises content that spreadsheet programs would execute as a formula.
- **Protected channels for `/mod nuke`:** core channels and channels with panels, tickets or giveaways can't be nuked.

## Tips for safe operation

- Prefer setting the bot token and dashboard secrets as environment variables (`DISCORD_TOKEN`, `DASHBOARD_CLIENT_SECRET` …) instead of in `config.yml` – see [Configuration](Configuration-EN).
- Give Grumpy a high enough role, but only the permissions your modules need.
- Enable dashboard role rules if not everyone with "Manage Server" should be able to change everything in the panel.
- Install updates promptly – see [Update & deploy](Update-and-Deploy-EN).
- Please don't post security issues publicly; report them directly to the developer (darksoon).

## See also

- [Permission model](Permissions-EN)
- [Moderation](GrumpyMod-EN) · [Welcome & verification](GrumpyWelcome-EN)
- [Dashboard](Dashboard-EN)
