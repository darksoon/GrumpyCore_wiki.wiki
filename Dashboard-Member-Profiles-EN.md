# Dashboard: Members

> 🇩🇪 [Deutsche Version](Dashboard-Member-Profiles)

Since version 2.2.0, **Mitglieder & Moderation → Mitglieder** (members & moderation → members) offers a searchable member list and, for every person, a **profile** with everything Grumpy knows about them.

> "Alle Mitglieder des Servers. Klick auf eine Person öffnet ihr Profil mit allem, was Grumpy über sie weiß." (all members of the server; clicking a person opens their profile with everything Grumpy knows about them)

The page exists on **every** server; data is kept separate per server.

## Who can see it?

- List and profile require the area **Mitgliederprofile** (member profiles, `members`) with at least "Lesen" (read) ([dashboard access](Dashboard-EN#dashboard-access-area-permissions)). Without role rules, owners, administrators and members with "Manage Server" have it.
- **Profile sections follow your other area permissions.** A section only appears if you may at least read the corresponding area – otherwise it says "Für diesen Abschnitt fehlt dir der Dashboard-Zugriff." (you lack dashboard access for this section). The profile is therefore no back door to cases or tickets.
- **Changing roles in the profile** needs "Rollen verwalten: Bearbeiten" and follows the rules from [Dashboard: roles](Dashboard-Roles-EN).

## Member list

- Search field "Name, Nutzername oder ID …" (name, username or ID): finds display and user names from two letters on, or a complete ID. Members Grumpy doesn't currently hold in memory are found via Discord too.
- Columns: **Mitglied** (member: avatar, display name, username, badge **Bot** or "Timeout bis …" if applicable), **Höchste Rolle** (highest role), **Beigetreten** (joined).
- Sorted by display name, 50 per page.
- If the search finds nobody: "Niemand gefunden. Tipp: …" (nobody found; tip: the search finds display and user names from two letters on, or a complete ID).

![Member list with highest role and join date](images/dashboard/mitglieder.webp)

*Sample data: Member list with highest role and join date*

## The profile

Clicking a person – in the list or on a name anywhere in the dashboard – opens the profile. **Zurück zur Liste** (back to the list) returns.

![Member profile with roles, level, invites, cases and tickets](images/dashboard/mitgliederprofil.webp)

*Sample data: Member profile with roles, level, invites, cases and tickets*

### Header

Avatar, banner and accent colour (if set), display name, badges such as **Gebannt** (banned) or "Im Timeout bis …" (timed out until), and the key facts:

| Item | Meaning |
|---|---|
| Nutzername | Discord username |
| ID | Discord ID |
| Konto erstellt | account created, with "vor N Tagen" (N days ago) – helps judging new accounts |
| Beigetreten | joined the server, with "N days ago" |
| Server-Spitzname | server nickname, if set |
| Boostet seit | boosting since, if the person boosts |

Notices below: "Diese Person ist nicht (mehr) auf dem Server." (this person is not (or no longer) on the server; with the ban reason if banned – you only see the ban status with access to "Moderation und Fälle") or "Hat die Server-Regeln noch nicht bestätigt" (has not accepted the server rules yet).

### Sections

| Section | Content | Required area |
|---|---|---|
| **Rollen** (roles) | all of the person's roles; remove and add, see below | viewing always, changing with "Rollen verwalten: Bearbeiten" |
| **Level & XP** | level, total XP, leaderboard rank, progress bar to the next level | Levelsystem |
| **Einladungen** (invites) | invited by (person and invite code) plus own figures: counted (stayed + bonus), suspiciously new, left again | Einladungen |
| **Fälle** (cases) | count per type and the last 10 cases with moderator; the link **Alle Fälle ansehen** (view all cases) opens the [case history](Dashboard-Members-EN#fallhistorie-case-history) filtered to the person | Moderation und Fälle |
| **Tickets** | the person's last 10 tickets with status | Tickets |
| **Rollen auf Zeit** (temporary roles) | running temporary roles with "bis …" (until) | Temporäre Rollen |
| **Geburtstag** (birthday) | stored day and month | Geburtstage |

If "invited by" cannot be determined, it says "Nicht feststellbar (Vanity-Link, Discovery oder vor dem Tracking beigetreten)" (not determinable: vanity link, discovery or joined before tracking). Without cases: "Keine Einträge — eine weiße Weste." (no entries – a clean record).

### Roles in the profile

- The **×** on a role removes it after confirmation ("„*Role*“ von *Person* entfernen?").
- The **Rolle geben …** (give role) picker only shows roles you may assign: "Es erscheinen nur Rollen, die du selbst vergeben darfst (unter deiner höchsten Rolle, ohne Team-Rechte — außer du bist Administrator)." Roles with dashboard access and managed roles never appear there.

Every change is recorded in the [audit log](Dashboard-Audit-Log-EN) and in the Discord audit log.

## Names instead of IDs – everywhere

With 2.2.0 the whole dashboard shows names and avatars instead of bare IDs:

- Grumpy loads missing members in batches before displaying them.
- **Former members** (the person has left the server) appear greyed out with the badge **ehemalig** (former); the tooltip says "Nicht mehr auf dem Server" (no longer on the server).
- If an ID cannot be resolved at all, it says "Unbekannter Nutzer" (unknown user) – the ID is in the tooltip.
- Every name links to the profile.

## Examples

### Scenario: checking a new member

Someone stands out in chat. Search their name in **Mitglieder**, open the profile: **Konto erstellt** 2 days ago, **Eingeladen von** unknown, already one warning under **Fälle**. **Alle Fälle ansehen** takes you straight to the case history, where you can apply a timeout.

### Scenario: supporters with limited view

The role "Supporter" has **Mitgliederprofile: Lesen** and **Tickets: Lesen**, but no access to "Moderation und Fälle". In the profile supporters see a person's tickets; the **Fälle** section only shows "Für diesen Abschnitt fehlt dir der Dashboard-Zugriff."

## Troubleshooting

**Menu item "Mitglieder" is missing** – You lack the "Mitgliederprofile" area.

**Section shows "Für diesen Abschnitt fehlt dir der Dashboard-Zugriff."** – By design: you lack that section's area (see table).

**"Diese Person kennt Discord nicht."** (Discord doesn't know this person) – The ID belongs to no Discord account (typo or deleted account).

**No "Rolle geben …" picker** – You lack "Rollen verwalten: Bearbeiten" or the Discord permission "Manage Roles", or the person is no longer on the server.

## See also

- [Dashboard: roles](Dashboard-Roles-EN)
- [Dashboard: members & moderation](Dashboard-Members-EN)
- [Permission model](Permissions-EN)
