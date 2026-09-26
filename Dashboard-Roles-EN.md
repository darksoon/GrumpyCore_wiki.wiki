# Dashboard: Roles

> 🇩🇪 [Deutsche Version](Dashboard-Roles)

Since version 2.2.0 you manage your Discord server's roles directly in the dashboard: view, create, edit, move, delete and give to or take from members. You find the page under **Mitglieder & Moderation → Rollen** (members & moderation → roles).

> "Rollen des Servers ansehen, anlegen, bearbeiten und an Mitglieder vergeben. Es gelten dieselben Regeln wie in Discord: Du kannst nur Rollen unter deiner eigenen höchsten Rolle ändern." (view, create, edit and assign the server's roles; the same rules as in Discord apply: you can only change roles below your own highest role)

The page exists on **every** server Grumpy is on. There is no slash command for it – the dashboard talks to Discord directly.

## Who may do what?

Two things have to come together:

1. **Area "Rollen verwalten"** (`roles`) under [dashboard access](Dashboard-EN#dashboard-access-area-permissions): "Lesen" (read) shows the list, changes need "Bearbeiten" (edit). Without role rules, owners, administrators and members with "Manage Server" have the area automatically.
2. **Your real Discord permissions.** The dashboard never allows you more than Discord itself. Without "Manage Roles" you see "Du kannst die Rollen nur ansehen …" (you can only view the roles; changing them requires the Discord permission "Manage Roles").

If **Grumpy** lacks "Manage Roles", the top of the page says "Grumpy fehlt das Recht „Rollen verwalten“ …" (Grumpy lacks Manage Roles – nothing can be changed here).

## The rules

Grumpy checks every action against your current permissions and role position – the browser only offers the buttons that would actually succeed:

| Rule | What it means |
|---|---|
| **Below your highest role** | You can only change, delete or assign roles that are below your own highest role. Moving only works to positions below your highest role. The server owner is exempt. |
| **Below Grumpy's highest role** | Grumpy carries out the change – so the role (and its new position) must also be below **Grumpy's** highest role. |
| **Only grant your own permissions** | You can only add permissions to a role that you have yourself ("Du kannst nur Rechte vergeben, die du selbst hast."). Removing always works. |
| **Staff permissions for administrators only** | Permissions such as Administrator, Manage Server, Manage Roles, Manage Channels, Manage Webhooks, Manage Messages, Ban, Kick, Timeout Members and Mention @everyone may only be added by an **administrator** (or the owner) – even if you hold them individually. Only an administrator may also give roles with such permissions to members. |
| **Dashboard roles count as staff roles** | Roles listed under **Dashboard-Zugriff** grant dashboard access. They therefore count as dangerous: only administrators may change their permissions or assign them. |
| **Managed roles are read-only** | Roles of integrations and bots (including the booster role) can be neither changed, deleted nor assigned. |
| **@everyone** | Only the permissions can be changed – no name, no position, cannot be deleted or assigned. |

Permissions the dashboard does not offer for editing are preserved unchanged when saving.

## The role list

All roles are listed from top (highest position) to bottom. For each role you see:

- Colour dot, icon (if set), name, position (`#12`), member count, plus "separat angezeigt" (displayed separately) and "erwähnbar" (mentionable) if applicable.
- Badges: **Bot** or **Integration** (managed role), **Dashboard-Zugriff** (grants dashboard access and therefore counts like a staff role), **Team-Rechte** (has permissions like ban, manage roles or manage server; only administrators may assign and change it).
- A **lock** if the role is above your or Grumpy's highest role – view only.
- Buttons for **members**, **position** (enter a number, **Verschieben** – move), **edit** (pencil) and **delete** (bin) – each only if you may perform the action.

![Role list with team-permission and dashboard-access badges](images/dashboard/rollen.webp)

*Sample data: Role list with team-permission and dashboard-access badges*

Above the list: "Höhere Position = mehr Gewicht … Grumpy steht auf *N*." (higher position = more weight: whoever has a higher role can manage members with lower roles; Grumpy is at *N*).

## Creating a role

1. Click **Neue Rolle** (new role).
2. Fill in:

| Field | Meaning |
|---|---|
| Name | 1–100 characters |
| Farbe (colour) | Colour of the name in the member list. Black (`#000000`) means "no colour". |
| In der Mitgliederliste separat anzeigen | Display separately: members with this role form their own group in the sidebar. |
| Von allen erwähnbar (@Rolle) | Mentionable by everyone. Off: only people who may "Mention @everyone" can ping this role. |
| Rechte (permissions) | in groups (Allgemein general, Mitglieder members, Text, Sprache voice, Events, Erweitert advanced), each with a German explanation. Permissions marked red are staff permissions. |

3. **Rolle anlegen** (create role). Discord always creates new roles at the very bottom – use **Verschieben** afterwards if needed.

## Editing a role

The pencil lets you change name, colour, display, mentionability, permissions and – from server boost level 2 – a **Symbol (Emoji)** next to the name ("Rollen-Symbole gibt es erst ab Server-Boost-Stufe 2."). The rules above apply; nothing is saved if nothing changed.

![“Rolle bearbeiten” dialog with permission groups](images/dashboard/rollen-bearbeiten.webp)

*Sample data: “Rolle bearbeiten” dialog with permission groups*

## Moving a role

Enter the new position as a number and click **Verschieben**. The position must be at least 1 and below your and Grumpy's highest role ("Die neue Position muss unter deiner und Grumpys höchster Rolle liegen.").

## Deleting a role

Click the bin and confirm: "„*Role*“ wirklich löschen? *N* Mitglieder verlieren sie sofort. Das lässt sich nicht rückgängig machen." (really delete? N members lose it immediately; this cannot be undone).

## Assigning members

The people icon opens **Mitglieder mit „*Role*“** (members with the role):

- List of members holding this role, alphabetical (for very large roles the first 500: "Zeigt die ersten 500 von *N*."). Clicking a name opens the [member profile](Dashboard-Member-Profiles-EN).
- Search for a member at the top and add them with **+**; remove them in the list with **entfernen** (remove).

Both only work if you may assign the role (see the rules). You can also give and take roles directly in the [member profile](Dashboard-Member-Profiles-EN#roles-in-the-profile).

## Log

Every action is recorded in the [audit log](Dashboard-Audit-Log-EN) (action `roles`, e.g. "Rolle angelegt: VIP", "VIP: Rechte +ManageMessages", "VIP gegeben an Mira") and in the server's Discord audit log with the reason "Web-Dashboard: *your name*". Write actions are limited to 30 per minute.

## Examples

### Scenario: create an event role for the team

1. **Neue Rolle** → name "Event-Team", colour `#f1c40f`, "separat anzeigen" on, permissions: "Events erstellen" (create events), "Events verwalten" (manage events).
2. **Rolle anlegen** – it sits at the very bottom.
3. Enter a position (e.g. right below "Moderator") and click **Verschieben**.
4. People icon → add members.

### Scenario: supporters may hand out roles

The role "Supporter" has "Manage Roles" in Discord and **Rollen verwalten: Bearbeiten** in dashboard access. Supporters can then assign roles **below** "Supporter", such as "Verified" or "Event winner". Roles with staff permissions, dashboard roles and everything above "Supporter" stay locked for them.

## Troubleshooting

**View only, no buttons** – You lack "Manage Roles" in Discord or "Rollen verwalten: Bearbeiten" in the dashboard.

**Lock on a role** – It is at or above your highest role or above Grumpy's highest role. Move Grumpy's role up in the server settings or ask someone with a higher role.

**"Team-Rechte (…) dürfen nur Administratoren vergeben."** – You tried to add a staff permission, assign a role with staff permissions or change a dashboard role. Only administrators can do that.

**"Diese Rolle gehört zu einer Integration oder einem Bot …"** – Managed roles can only be changed via their integration.

**"Discord hat … abgelehnt."** (Discord rejected …) – Discord itself refused the change, e.g. because of a limit (max. 250 roles) or because the hierarchy changed in the meantime. Reload the page and try again.

## See also

- [Dashboard: members](Dashboard-Member-Profiles-EN)
- [Permission model](Permissions-EN)
- [Dashboard – getting in & access](Dashboard-EN)
