# Dashboard: Server-Backup

> 🇬🇧 [English version](Dashboard-Backup-EN)

Mit **Server-Backup** sicherst du die Struktur eines Discord-Servers – Rollen, Kategorien, Kanäle und Kanalrechte – als JSON-Datei und spielst sie auf demselben oder einem anderen Server wieder ein.

## Wer darf das?

Nur **Serverinhaber** und **Administratoren** des jeweiligen Servers. Der Menüpunkt erscheint nur für sie – unabhängig von den Rollenregeln unter [Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte).

## Was enthalten ist – und was nicht

| Enthalten | Nicht enthalten |
|---|---|
| Rollen: Name, Farbe, Rechte, „separat anzeigen“, erwähnbar, Position | von Integrationen/Bots verwaltete Rollen, @everyone |
| Kategorien, Text-, Ankündigungs-, Sprach-, Stage- und Forenkanäle: Name, Kategorie, Position, Thema, NSFW, Slowmode, Bitrate, Nutzerlimit | Threads und andere Kanaltypen |
| Kanalrechte (Überschreibungen für Rollen und Mitglieder) | Nachrichten, Mitglieder, Dateien |
| **Nur Hauptserver:** Grumpys Modulschalter (`addons`) sowie Kanal- und Rollenzuordnungen (`channels`, `roles`) | Bot-Datenbank, Zugangsdaten, Modul-YAML-Dateien |

Das Backup ersetzt also **kein** Backup des Bots selbst. Wie du Datenbank und Configs sicherst, steht unter [Backups & Logs](Backups-and-Logs).

## Backup erstellen

1. **Server-Backup** öffnen.
2. **Backup herunterladen** – die Datei wird auf deinem Gerät gespeichert.

Das Erstellen wird im [Audit-Log](Dashboard-Audit-Log) vermerkt. Seit 2.1.1 ist der Export eine geschützte Aktion (POST mit CSRF-Schutz) statt eines einfachen Links: Er lässt sich nur über den Knopf auf dieser Seite auslösen, nicht über eine aufgerufene oder eingebettete Adresse.

## Backup importieren

1. Unter **Backup importieren** die JSON-Datei wählen (max. 2 MB).
2. **Vorschau erstellen**. Grumpy vergleicht das Backup mit dem aktuellen Server und zeigt für **Rollen** und **Kategorien und Kanäle** je Eintrag:
   - **Neu** – wird angelegt
   - **Ändern** – existiert, mit Liste der Unterschiede
   - **Unverändert**
   - **Übersprungen** – mit Grund (z. B. mehrere Rollen mit demselben Namen, Kanaltyp passt nicht)
3. Dazu kommen **Bot-Einstellungen** (nur Hauptserver) und Warnungen.
4. Häkchen bei „Ich habe die Vorschau geprüft. Grumpy darf die angezeigten Rollen, Kanäle und Bot-Zuordnungen erstellen oder ändern.“ setzen.
5. **Import ausführen**. Am Ende siehst du, was erstellt, geändert, übersprungen wurde und welche Fehler auftraten.

![Server-Backup mit Import-Vorschau](images/dashboard/server-backup.webp)

*Beispieldaten: Server-Backup mit Import-Vorschau*

### So ordnet Grumpy zu

- **Derselbe Server:** Zuordnung über die IDs – ideal, um einen alten Stand wiederherzustellen.
- **Anderer Server:** Zuordnung über den **Namen** (bei Kanälen: Name + Typ + Kategorie). Gibt es mehrere Treffer, wird der Eintrag übersprungen.
- Kanalrechte werden auf die zugeordneten Rollen umgeschrieben. Rechte für einzelne Mitglieder lassen sich nur auf demselben Server übertragen.
- Rollenpositionen werden nur auf demselben Server verglichen.

### Sicherheitsnetz

- **Der Import löscht nichts.** Rollen und Kanäle, die nicht im Backup stehen, bleiben. Nicht im Backup enthaltene Berechtigungen bleiben bestehen.
- Hat sich der Server seit der Vorschau geändert, wird der Import abgelehnt – erstelle dann eine neue Vorschau.
- Es läuft immer nur ein Import pro Server gleichzeitig.
- Grumpy braucht **Rollen verwalten** und **Kanäle verwalten**, sonst bricht der Import vorher mit einem Hinweis ab. Rollen oberhalb von Grumpys höchster Rolle kann er nicht bearbeiten.
- **Deine Rollenhierarchie gilt:** Bestehende Rollen, die auf oder über deiner höchsten Rolle liegen, ändert der Import nicht, und er verschiebt keine Rolle auf oder über deine höchste Rolle – solche Einträge landen unter „Übersprungen“ („liegt auf oder über deiner höchsten Rolle“). Nur der Serverinhaber ist davon ausgenommen.

### Bot-Einstellungen

Enthält das Backup Bot-Einstellungen und importierst du auf dem **Hauptserver**, übernimmt Grumpy Modulschalter sowie Kanal- und Rollenzuordnungen – soweit die Kanäle und Rollen zugeordnet werden konnten. Geänderte **Modulschalter wirken erst nach einem Bot-Neustart**. Auf anderen Servern werden Bot-Einstellungen übersprungen („Bot-Einstellungen lassen sich nur auf Grumpys Hauptserver importieren.“).

## Beispiel: Testserver nach dem Vorbild des Hauptservers

1. Auf dem Hauptserver **Backup herunterladen**.
2. Grumpy auf den Testserver einladen, dort **Server-Backup** öffnen und die Datei importieren.
3. In der Vorschau werden alle Rollen und Kanäle als **Neu** angezeigt. Bot-Einstellungen sind „nicht verfügbar“, weil der Testserver nicht der Hauptserver ist.
4. Import ausführen – der Testserver hat danach dieselbe Struktur und dieselben Kanalrechte.

## Häufige Probleme

**„Die Datei ist kein gültiges Grumpy-Server-Backup …“** – Die Datei stammt nicht aus dem Dashboard oder wurde verändert.

**„Import fehlgeschlagen. Falls sich der Server seit der Vorschau geändert hat, erstelle eine neue Vorschau.“** – Genau das tun.

**Viele Einträge „Übersprungen“** – Auf dem Zielserver gibt es mehrere Rollen/Kanäle mit gleichem Namen. Umbenennen oder aufräumen und neue Vorschau erstellen.

## Siehe auch

- [Backups & Logs](Backups-and-Logs) – Datenbank und Configs sichern
- [Dashboard – Einstieg & Zugriff](Dashboard)
