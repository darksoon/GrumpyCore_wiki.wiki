# Dashboard: Members

> 🇩🇪 [Deutsche Version](Dashboard-Member-Profiles)

Since version 2.2.0, **Members & moderation → Members** (members & moderation → members) offers a searchable member list and, for every person, a **profile** with everything Grumpy knows about them.

> "Everyone on the server. Click a person to open their profile with everything Grumpy knows about them." (all members of the server; clicking a person opens their profile with everything Grumpy knows about them)

The page exists on **every** server; data is kept separate per server.

## Who can see it?

- List and profile require the area **Member profiles** (member profiles, `members`) with at least "View" (read) ([dashboard access](Dashboard-EN#dashboard-access-area-permissions)). Without role rules, owners, administrators and members with "Manage Server" have it.
- **Profile sections follow your other area permissions.** A section only appears if you may at least read the corresponding area – otherwise it says "You don’t have dashboard access to this section." (you lack dashboard access for this section). The profile is therefore no back door to cases or tickets.
- **Changing roles in the profile** needs "Rollen verwalten: Bearbeiten" and follows the rules from [Dashboard: roles](Dashboard-Roles-EN).

## Member list

- Search field "Name, username or ID …" (name, username or ID): finds display and user names from two letters on, or a complete ID. Members Grumpy doesn't currently hold in memory are found via Discord too.
- Columns: **Member** (member: avatar, display name, username, badge **Bot** or "Timeout bis …" if applicable), **Highest role** (highest role), **Joined** (joined).
- Sorted by display name, 50 per page.
- If the search finds nobody: "Niemand gefunden. Tipp: …" (nobody found; tip: the search finds display and user names from two letters on, or a complete ID).

![Member list with highest role and join date](images/dashboard/mitglieder-en.webp)

*Sample data: Member list with highest role and join date*

## The profile

Clicking a person – in the list or on a name anywhere in the dashboard – opens the profile. **Back to list** (back to the list) returns.

![Member profile with roles, level, invites, cases and tickets](images/dashboard/mitgliederprofil-en.webp)

*Sample data: Member profile with roles, level, invites, cases and tickets*

### Header

Avatar, banner and accent colour (if set), display name, badges such as **Banned** (banned) or "Im Timeout bis …" (timed out until), and the key facts:

| Item | Meaning |
|---|---|
| Nutzername | Discord username |
| ID | Discord ID |
| Account created | account created, with "vor N Tagen" (N days ago) – helps judging new accounts |
| Beigetreten | joined the server, with "N days ago" |
| Server-Spitzname | server nickname, if set |
| Boostet seit | boosting since, if the person boosts |

Notices below: "This person is not (or no longer) on the server." (this person is not (or no longer) on the server; with the ban reason if banned – you only see the ban status with access to "Moderation and cases") or "Has not accepted the server rules yet" (has not accepted the server rules yet).

### Sections

| Section | Content | Required area |
|---|---|---|
| **Roles** (roles) | all of the person's roles; remove and add, see below | viewing always, changing with "Rollen verwalten: Bearbeiten" |
| **Levels & XP** | level, total XP, leaderboard rank, progress bar to the next level | Levelsystem |
| **Invites** (invites) | invited by (person and invite code) plus own figures: counted (stayed + bonus), suspiciously new, left again | Einladungen |
| **Cases** (cases) | count per type and the last 10 cases with moderator; the link **View all cases** (view all cases) opens the [case history](Dashboard-Members-EN#fallhistorie-case-history) filtered to the person | Moderation and cases |
| **Tickets** | the person's last 10 tickets with status | Tickets |
| **Temporary roles** (temporary roles) | running temporary roles with "bis …" (until) | Temporary roles |
| **Birthday** (birthday) | stored day and month | Geburtstage |

If "invited by" cannot be determined, it says "Unknown (vanity link, Discovery, or joined before tracking started)" (not determinable: vanity link, discovery or joined before tracking). Without cases: "No entries — a clean record." (no entries – a clean record).

### Roles in the profile

- The **×** on a role removes it after confirmation ("„*Role*“ von *Person* entfernen?").
- The **Add role …** (give role) picker only shows roles you may assign: "Only roles you are allowed to assign yourself are shown (below your highest role, without staff permissions — unless you are an administrator)." Roles with dashboard access and managed roles never appear there.

Every change is recorded in the [audit log](Dashboard-Audit-Log-EN) and in the Discord audit log.

## Names instead of IDs – everywhere

With 2.2.0 the whole dashboard shows names and avatars instead of bare IDs:

- Grumpy loads missing members in batches before displaying them.
- **Former members** (the person has left the server) appear greyed out with the badge **former** (former); the tooltip says "No longer on the server" (no longer on the server).
- If an ID cannot be resolved at all, it says "Unknown user" (unknown user) – the ID is in the tooltip.
- Every name links to the profile.

## Examples

### Scenario: checking a new member

Someone stands out in chat. Search their name in **Members**, open the profile: **Account created** 2 days ago, **Invited by** unknown, already one warning under **Cases**. **View all cases** takes you straight to the case history, where you can apply a timeout.

### Scenario: supporters with limited view

The role "Supporter" has **Mitgliederprofile: Lesen** and **Tickets: Lesen**, but no access to "Moderation and cases". In the profile supporters see a person's tickets; the **Cases** section only shows "You don’t have dashboard access to this section."

## Troubleshooting

**Menu item "Members" is missing** – You lack the "Member profiles" area.

**Section shows "You don’t have dashboard access to this section."** – By design: you lack that section's area (see table).

**"Discord doesn't know this person."** (Discord doesn't know this person) – The ID belongs to no Discord account (typo or deleted account).

**No "Rolle geben …" picker** – You lack "Rollen verwalten: Bearbeiten" or the Discord permission "Manage Roles", or the person is no longer on the server.

## See also

- [Dashboard: roles](Dashboard-Roles-EN)
- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Permission model](Permissions-EN)
