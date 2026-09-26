# Changelog

> 🇩🇪 [Deutsche Version](Changelog)

The complete change log lives in the repository: **[CHANGELOG.md](https://dev.sven-neurath.de/darksoon/GrumpyCore/src/branch/main/CHANGELOG.md)**. This is just the summary. The version you are running is shown in the console start banner (`GrumpyCore v…`) and in the dashboard's bottom left (version + commit).

## Versioning

Grumpy follows [SemVer](https://semver.org/):

- **Patch** (`2.1.1`) – bug fixes
- **Minor** (`2.2.0`) – new features
- **Major** (`3.0.0`) – changes that break existing configs or workflows

## 2.1.0 – 2026-09-26

- **Web dashboard** with Discord login: overview with trends, module toggles and settings editor, tickets with transcripts, case history, giveaways, Minecraft control, content & automations, members & moderation, role permissions per area, server backup with import preview. → [Dashboard](Dashboard-EN)
- **New modules:** [Minecraft](GrumpyMinecraft-EN), [temporary roles](GrumpyTempRoles-EN), [invites](GrumpyInvites-EN), [embed builder](GrumpyEmbed-EN), [events](GrumpyEvents-EN), [announcements](GrumpyAnnouncements-EN), [giveaways](GrumpyGiveaways-EN), [server stats](GrumpyServerstats-EN), [RSS](GrumpyRss-EN), [YouTube](GrumpyYoutube-EN)/[Twitch](GrumpyTwitch-EN), [triggers](GrumpyTriggers-EN) and the central [`/settings`](GrumpySettings-EN) command.
- **Extensions:** sticky roles, boost announcements, `/mod nuke`, `/mod purge`, `/mod slowmode`, URLhaus list matching, mod log search and export, leveling seasons, ticket statistics and more.
- Security audit implemented (including SSRF protection of the banner preview, stricter ticket and settings permissions).

## 2.0.0

Baseline of the 2.x series (last release tag `v2.0.0-build.31`, 2026-06-01).

## See also

- [Update & deploy](Update-and-Deploy-EN)
