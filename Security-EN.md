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
| Role safety | privilege escalation via self-assignable or automatically granted roles | built in, see [permission model](Permissions-EN) |
| Dashboard permission model | access beyond one's areas, roles above one's own standing | built in, areas under **Dashboard access** |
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
- Before the CAPTCHA Grumpy checks account age, avatar and blocked name patterns. Since 2.1.1 the name patterns are simple wildcard patterns (`*`, `?`) instead of regular expressions – so even a badly written pattern cannot slow down the bot and the dashboard.
- Grumpy only grants `roles.unverified` and `roles.member` if they are harmless (no staff permissions, no dashboard access, not managed, below Grumpy) – re-checked on every join or verification.
- The CAPTCHA arrives via DM as an arithmetic question or distorted image; after too many failed attempts a kick, ban or nothing follows (configurable).
- During a join wave the server goes into lockdown: verification is paused and new joins can be kicked or banned automatically.

Details: [Welcome & verification](GrumpyWelcome-EN).

## Role safety

- For self-assignable roles, temporary roles and role commands Grumpy checks hierarchy and dangerous permissions before a role can be handed out. Roles with permissions like Administrator, Ban Members or Manage Messages can only be set up by an administrator.
- **Every field through which Grumpy grants roles** is checked on save like a direct grant by you: verification roles (`roles.unverified`, `roles.member`), birthday role, level and invite reward roles and the team roles of ticket categories. A newly entered role must be below your highest role and may not carry staff permissions (unless you are an administrator).
- **Again at runtime:** before every automatic grant – verification, birthday, level and invite rewards, a click on a self-assignable role, a role command – Grumpy re-checks the role. If it has meanwhile gained staff permissions or grants dashboard access, it is not handed out.
- **Dashboard roles count as dangerous.** Roles that receive areas under **Dashboard access** carry no Discord permissions but allow changes to the bot. They are therefore treated exactly like roles with staff permissions.
- **`role-toggle` commands** may only be created by members with "Manage Roles" – otherwise anyone could hand themselves roles via a command.
- Sticky roles never restore roles with dangerous permissions and nothing after a ban.
- Mod actions respect the role hierarchy; automatic escalation only goes up to the permissions of the warning moderator.

Details: [Permission model](Permissions-EN).

## Mention protection

- Welcome messages, the mod log, the server audit and many other bot messages never trigger `@everyone`, `@here` or role pings, even if the text contains them.
- Whoever picks a ping role when setting up an announcement or feed must be allowed to ping that role themselves – `@everyone`, `@here` and non-mentionable roles require "Mention @everyone, @here and All Roles". When editing, the ping role already stored is also checked against the editor.
- The same applies to the ping roles of ticket categories (`pingRoleIds`) and the anti-nuke alert (`roles.alert-ping`).
- The birthday message only pings the birthday person – `@everyone`, `@here` or roles in the text trigger nothing.

## Outgoing request protection

When Grumpy fetches addresses someone entered – RSS feeds, radio streams, image previews in the dashboard – the following applies:

- **Public** addresses only. Local, private and reserved networks (e.g. `127.0.0.1`, `10.x`, `192.168.x`, link-local) are rejected.
- The checked IP is pinned for the connection so a DNS trick between check and fetch doesn't work.
- Every redirect is checked again; the number of redirects and the response size are limited.
- **Images** (welcome background, previews) are only loaded via `https://`, at most 4 MB and 4096 × 4096 pixels – the size is checked before decoding. At most two image previews run at the same time.
- **Radio stations:** stream URLs must be `http(s)`, may not contain credentials and must resolve publicly – checked on the radio page, in the settings editor and before every station switch.
- **Minecraft:** ping targets may not be loopback, link-local or metadata addresses; error messages reveal no internal details. The Pelican key is bound to the panel address (`https://` only): if the address changes, the key has to be entered again.

## Dashboard baseline protection

- **Login via Discord only** (OAuth2, only `identify` and `guilds`, with `state` check). Grumpy stores no Discord token.
- **Only with a shared server:** only people who share at least one server with Grumpy get a session. Optionally `dashboard.allowedGuildIds` restricts the dashboard to specific servers.
- **Session:** random session ID in a signed `httpOnly` cookie (`SameSite=Lax`, on HTTPS `Secure` and with the `__Host-` prefix so subdomains cannot set it). The database only stores a hash of the ID. Valid for at most 7 days, ends after **3 days without use**; at most **5 sessions per person** (a sixth sign-in ends the one unused for the longest time). Logging out ends the session on the server, **Sign out everywhere** (log out everywhere) ends all of the person's sessions. Existing logins stayed valid when updating to 2.1.1.
- **After login** the redirect only leads to pages of the dashboard itself.
- **Permissions fresh on every request:** access and area permissions are checked against Discord on every call, not taken from the session. Authentication, cross-site protection and rate limits apply to the endpoint actually called and before the request body is processed.
- **Areas per module:** a module's settings belong to that module's area. **Moderation** (automod/anti-nuke), **Welcome** (verification) and **Minecraft** (Pelican) may only be changed by owners and administrators.
- **Only what you may see:** the overview only shows activity from areas you may read (dashboard changes only for admins). Ticket actions only work for tickets whose channel you can see. Profile sections follow your area permissions.
- **Like in Discord:** role management, backup import and role grants respect your role hierarchy – the dashboard never passes Grumpy's higher standing on to you. Only administrators grant staff permissions and dashboard roles. You cannot credit XP or bonus invites to yourself; counters (which rename channels) need "Manage Channels".
- **Backup export** is a protected POST action, not a link you can open.
- **Cross-site request protection:** changes require a dedicated header and a matching `Origin`.
- **Rate limits** on login and API, plus security headers (Content Security Policy, no embedding in foreign pages, `nosniff`).
- **Secrets stay secret:** fields like API keys, secrets and tokens are only sent to the browser masked. On save the old value is kept unless you enter a new one.
- **Transcripts** are displayed in an isolated frame (sandbox).
- **Global settings** (modules, channels & roles, dashboard access) can only be changed via the main server.
- **Audit:** every change is written to the dashboard audit and posted as an embed in the mod log **of the affected server** – changes on other servers don't show up in the main server's mod log. See [Audit log](Dashboard-Audit-Log-EN).

Run the dashboard behind a reverse proxy with TLS and don't expose its port directly to the internet. By default `dashboard.trustProxy` only trusts the Docker gateway and loopback. More in [Dashboard](Dashboard-EN) and [Configuration](Configuration-EN).

## More safeguards

- **Gateway watchdog:** if Grumpy has no connection to Discord for five minutes, it exits with a message to the error webhook (`errorWebhook`) and Pelican/Docker restarts it. On fatal errors (e.g. invalid token, missing intents) it exits immediately instead of idling.
- **Robust settings:** a typo in a module YAML only resets the affected field to its default, not the whole module.
- **CSV export:** `/mod modlog-export` neutralises content that spreadsheet programs would execute as a formula.
- **Protected channels for `/mod nuke`:** core channels and channels with panels, tickets or giveaways can't be nuked.

## Tips for safe operation

- Prefer setting the bot token and dashboard secrets as environment variables (`DISCORD_TOKEN`, `DASHBOARD_CLIENT_SECRET` …) instead of in `config.yml` – see [Configuration](Configuration-EN).
- Give Grumpy a high enough role, but only the permissions your modules need.
- Enable dashboard role rules if not everyone with "Manage Server" should be able to change everything in the panel.
- Set your own random `sessionSecret` (otherwise it is derived from the client secret and the log warns). Changing it logs everyone out once.
- If you suspect a compromised account: **Sign out everywhere** (log out everywhere) in the dashboard.
- Install updates promptly – see [Update & deploy](Update-and-Deploy-EN).
- Please don't post security issues publicly; report them directly to the developer (darksoon).

## See also

- [Permission model](Permissions-EN)
- [Moderation](GrumpyMod-EN) · [Welcome & verification](GrumpyWelcome-EN)
- [Dashboard](Dashboard-EN)
