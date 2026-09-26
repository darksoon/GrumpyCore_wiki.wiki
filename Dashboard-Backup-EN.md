# Dashboard: Server backup

> 🇩🇪 [Deutsche Version](Dashboard-Backup)

With **Server-Backup** you save the structure of a Discord server – roles, categories, channels and channel permissions – as a JSON file and restore it on the same or another server.

## Who may do this?

Only **server owners** and **administrators** of the respective server. The menu item only appears for them – regardless of the role rules under [dashboard access](Dashboard-EN#dashboard-access-area-permissions).

## What is included – and what is not

| Included | Not included |
|---|---|
| Roles: name, colour, permissions, "display separately", mentionable, position | roles managed by integrations/bots, @everyone |
| Categories, text, announcement, voice, stage and forum channels: name, category, position, topic, NSFW, slow mode, bitrate, user limit | threads and other channel types |
| Channel permissions (overwrites for roles and members) | messages, members, files |
| **Main server only:** Grumpy's module toggles (`addons`) and channel/role assignments (`channels`, `roles`) | bot database, credentials, module YAML files |

So the backup does **not** replace a backup of the bot itself. How to back up the database and configs is described in [Backups & logs](Backups-and-Logs-EN).

## Creating a backup

1. Open **Server-Backup**.
2. **Backup herunterladen** (download backup) – the file is saved on your device.

Creating a backup is recorded in the [audit log](Dashboard-Audit-Log-EN). Since 2.1.1 the export is a protected action (POST with CSRF protection) instead of a plain link: it can only be triggered via the button on this page, not by opening or embedding an address.

## Importing a backup

1. Under **Backup importieren** (import backup) choose the JSON file (max. 2 MB).
2. **Vorschau erstellen** (create preview). Grumpy compares the backup with the current server and shows for **Rollen** (roles) and **Kategorien und Kanäle** (categories and channels) per entry:
   - **Neu** (new) – will be created
   - **Ändern** (change) – exists, with a list of differences
   - **Unverändert** (unchanged)
   - **Übersprungen** (skipped) – with reason (e.g. several roles with the same name, channel type mismatch)
3. In addition you see **Bot-Einstellungen** (bot settings, main server only) and warnings.
4. Tick "Ich habe die Vorschau geprüft. Grumpy darf die angezeigten Rollen, Kanäle und Bot-Zuordnungen erstellen oder ändern." (I have checked the preview …).
5. **Import ausführen** (run import). At the end you see what was created, changed and skipped, and any errors.

![Server backup with import preview](images/dashboard/server-backup.webp)

*Sample data: Server backup with import preview*

### How Grumpy matches entries

- **Same server:** matching by ID – ideal for restoring an older state.
- **Different server:** matching by **name** (for channels: name + type + category). If there are several matches, the entry is skipped.
- Channel permissions are rewritten to the matched roles. Permissions for individual members can only be transferred on the same server.
- Role positions are only compared on the same server.

### Safety net

- **The import deletes nothing.** Roles and channels that are not in the backup remain. Permissions not contained in the backup remain as they are.
- If the server has changed since the preview, the import is rejected – create a new preview then.
- Only one import per server can run at a time.
- Grumpy needs **Manage Roles** and **Manage Channels**; otherwise the import stops beforehand with a notice. Roles above Grumpy's highest role cannot be edited by it.
- **Your role hierarchy applies:** the import does not change existing roles at or above your highest role and does not move any role to or above your highest role – such entries end up as "Übersprungen" (skipped, "liegt auf oder über deiner höchsten Rolle"). Only the server owner is exempt.

### Bot settings

If the backup contains bot settings and you import on the **main server**, Grumpy applies module toggles and channel/role assignments – as far as the channels and roles could be matched. Changed **module toggles only take effect after a bot restart**. On other servers bot settings are skipped ("Bot-Einstellungen lassen sich nur auf Grumpys Hauptserver importieren.").

## Example: test server modelled on the main server

1. On the main server, **Backup herunterladen**.
2. Invite Grumpy to the test server, open **Server-Backup** there and import the file.
3. The preview shows all roles and channels as **Neu**. Bot settings are "not available" because the test server is not the main server.
4. Run the import – the test server now has the same structure and channel permissions.

## Troubleshooting

**"Die Datei ist kein gültiges Grumpy-Server-Backup …"** – The file was not created by the dashboard or has been modified.

**"Import fehlgeschlagen. Falls sich der Server seit der Vorschau geändert hat, erstelle eine neue Vorschau."** – Do exactly that: create a new preview.

**Many entries "Übersprungen"** – The target server has several roles/channels with the same name. Rename or clean up and create a new preview.

## See also

- [Backups & logs](Backups-and-Logs-EN) – backing up the database and configs
- [Dashboard – getting in & access](Dashboard-EN)
