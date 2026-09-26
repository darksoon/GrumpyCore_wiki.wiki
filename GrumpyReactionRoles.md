# Selbst wählbare Rollen (`reactionroles`)

> 🇬🇧 [English version](GrumpyReactionRoles-EN)

Mitglieder holen sich Rollen selbst – per Button oder Auswahlmenü in einem Panel, das Grumpy in einen Kanal postet. Typisch für Ping-Rollen, Spiele, Pronomen oder Farben.

| | |
|---|---|
| Addon-Schalter | `addons.reactionroles` in `config.yml` |
| Einstellungen | `configs/modules/reactionroles.yml` (im Dashboard: Module → Selbst wählbare Rollen); Panels, Gruppen und Rollen liegen in der Datenbank |
| Dashboard | ja – Inhalte & Automationen → Selbst wählbare Rollen |
| Kanäle/Rollen aus config.yml | keine |

## Wofür

Ein **Panel** ist eine Embed-Nachricht mit Titel, Beschreibung und Farbe. Darin liegen bis zu **5 Gruppen** (Discord erlaubt 5 Zeilen pro Nachricht). Jede Gruppe ist entweder:

- **Buttons** – ein Klick schaltet die Rolle an oder aus, oder
- **Dropdown (Auswahlmenü)** – man wählt Rollen aus einer Liste; abgewählte Rollen werden entfernt.

Pro Gruppe gehen bis zu **25 Rollen**. Zusätzlich kannst du pro Gruppe festlegen:

- **Max. Auswahl** – `0` = unbegrenzt, `1` = exklusiv (bei Buttons tauscht Grumpy die alte Rolle automatisch gegen die neue), sonst die Höchstzahl.
- **Pflicht-Rolle** – nur wer diese Rolle hat, darf in der Gruppe wählen (z. B. „Verifiziert“).
- **Platzhalter** für das Dropdown.

## Einrichten

### Im Dashboard

1. **Inhalte & Automationen → Selbst wählbare Rollen** öffnen. Zum Bearbeiten brauchst du „Rollen verwalten“, sonst kannst du nur ansehen.
2. **Neues Panel** anlegen: Kanal, Titel, Beschreibung, Farbe.
3. **Gruppe hinzufügen**: Darstellung (Buttons oder Auswahlmenü), Max. Auswahl, Pflicht-Rolle, Überschrift.
4. **Rolle hinzufügen**: Rolle, Beschriftung, Emoji, Beschreibung (nur Auswahlmenü), Button-Farbe (Blau, Grau, Grün, Rot). Gruppen und Rollen lassen sich mit „Nach oben/Nach unten“ sortieren.
5. **Posten** klicken. Nach Änderungen zeigt das Dashboard „Aktualisieren“ – dann wird die bestehende Nachricht angepasst.

![Selbst wählbare Rollen: Panel mit Button- und Auswahlmenü-Gruppe](images/dashboard/reaction-roles.webp)

*Beispieldaten: Selbst wählbare Rollen: Panel mit Button- und Auswahlmenü-Gruppe*

### Per Befehl

1. `/reactionrole panel create channel:#rollen title:"Wähle deine Rollen"`
2. `/reactionrole group add panel-id:… style:Buttons max:0`
3. `/reactionrole role add panel-id:… group-id:… role:@Minecraft emoji:⛏️`
4. `/reactionrole panel deploy panel-id:…`

`panel-id` und `group-id` wählst du bequem über die Autovervollständigung aus.

## Befehle

Alle Befehle brauchen **Rollen verwalten**.

| Befehl | Wer darf | Was passiert |
|---|---|---|
| `/reactionrole panel create channel title [description] [color]` | Rollen verwalten | Legt ein neues Panel an (noch nicht gepostet). Farbe als `#RRGGBB`, sonst `defaultColor`. |
| `/reactionrole panel edit panel-id [title] [description] [color]` | Rollen verwalten | Ändert Titel, Beschreibung oder Farbe. Danach neu posten. |
| `/reactionrole panel delete panel-id` | Rollen verwalten | Löscht das Panel samt Discord-Nachricht. |
| `/reactionrole panel deploy panel-id` | Rollen verwalten | Postet das Panel oder aktualisiert die bestehende Nachricht. |
| `/reactionrole panel list` | Rollen verwalten | Alle Panels mit Kanal und Status (gepostet / nicht gepostet). |
| `/reactionrole panel info panel-id` | Rollen verwalten | Details: Gruppen, Rollen, Max. Auswahl, Pflicht-Rolle. |
| `/reactionrole group add panel-id style [label] [max] [required-role] [placeholder]` | Rollen verwalten | Fügt eine Gruppe hinzu. `style`: Buttons oder Dropdown. `max` 0–25. |
| `/reactionrole group remove panel-id group-id` | Rollen verwalten | Entfernt die Gruppe mit allen Rollen. |
| `/reactionrole role add panel-id group-id role [label] [emoji] [description] [style]` | Rollen verwalten | Fügt eine Rolle hinzu. `label` max. 80 Zeichen, `description` max. 100 (nur Dropdown), `style` = Button-Farbe. |
| `/reactionrole role remove panel-id group-id role` | Rollen verwalten | Entfernt die Rolle aus der Gruppe. |

Nach Änderungen an Gruppen oder Rollen erinnert Grumpy dich an `/reactionrole panel deploy`.

## Einstellungen

Datei: `configs/modules/reactionroles.yml`

| Key | Standard | Bedeutung |
|---|---|---|
| `enabled` | `true` | Reaction Roles aktiv. Aus = Buttons und Menüs antworten mit „deaktiviert“. |
| `defaultColor` | `#5865F2` | Standardfarbe für neue Panels (`#RRGGBB`). |

In der Datenbank gespeichert werden je **Panel**: Kanal, Titel, Beschreibung, Farbe, Nachrichten-ID; je **Gruppe**: Darstellung, Überschrift, Max. Auswahl, Pflicht-Rolle, Platzhalter, Reihenfolge; je **Rolle**: Rollen-ID, Beschriftung, Emoji, Beschreibung, Button-Farbe, Reihenfolge.

### Schutz vor Rechteausweitung

Beim Hinzufügen einer Rolle prüft Grumpy (im Befehl und im Dashboard gleich):

- Du selbst brauchst „Rollen verwalten“, und die Rolle muss **unter deiner höchsten Rolle** liegen.
- Die Rolle muss unter Grumpys höchster Rolle liegen.
- Verwaltete Rollen (Bots, Integrationen, Booster) und `@everyone` sind nicht erlaubt.
- Rollen mit Team-/Admin-Rechten (z. B. Administrator, Rollen verwalten, Bannen) darf nur ein **Administrator** in ein Panel aufnehmen. Rollen, die Dashboard-Zugriff geben, zählen genauso.

Zusätzlich prüft Grumpy **bei jedem Klick**: Hat eine Rolle nachträglich Team-Rechte bekommen oder gibt sie inzwischen Dashboard-Zugriff, wird sie **nicht** vergeben – auch nicht, wenn ein Administrator sie früher eingerichtet hat. Das Mitglied sieht „Diese Rolle hat inzwischen sensible Rechte — Selbst-Zuweisung blockiert.“ bzw. im Auswahlmenü „sensible Rechte — blockiert“. Entfernen der Rolle bleibt möglich.

## Beispiele

### Szenario: Benachrichtigungs-Rollen per Button

Gruppe `style:Buttons max:0`, Rollen „Update-Ping“, „Event-Ping“, „Stream-Ping“. Jeder Klick schaltet die jeweilige Rolle um.

### Szenario: Genau eine Farbe

Gruppe `style:Buttons max:1` mit Farbrollen. Klickt jemand eine neue Farbe, nimmt Grumpy die alte automatisch weg.

### Szenario: Spiele-Auswahl nur für Verifizierte

Gruppe `style:Dropdown max:5 required-role:@Mitglied placeholder:"Deine Spiele…"`. Ohne die Rolle „Mitglied“ lehnt Grumpy die Auswahl ab.

## Häufige Probleme

**„Zu hoch in der Hierarchie“** – Die Rolle liegt über Grumpys höchster Rolle. In den Servereinstellungen Grumpys Rolle nach oben ziehen.

**„Steht gleich hoch oder über deiner höchsten Rolle“** – Du kannst nur Rollen unterhalb deiner eigenen höchsten Rolle aufnehmen.

**„Trägt Team-/Admin-Rechte“** – Solche Rollen darf nur ein Administrator in ein Panel aufnehmen.

**Panel-Nachricht gelöscht** – Grumpy merkt das und vergisst die Nachricht. Mit `/reactionrole panel deploy` (oder „Posten“ im Dashboard) neu posten.

**„Zu viele Action Rows“ / „Maximal 5 Gruppen“** – Discord erlaubt 5 Zeilen pro Nachricht. Gruppen reduzieren oder ein zweites Panel anlegen.

**„Diese Gruppe existiert nicht mehr“** beim Klick – Das gepostete Panel ist veraltet. Neu posten.

**„Ich habe keine SendMessages-Berechtigung“** – Grumpy braucht im Zielkanal „Nachrichten senden“ und „Kanal ansehen“.

## Siehe auch

- [Dashboard: Inhalte & Automationen](Dashboard-Content)
- [Rechtemodell](Permissions)
- [Rollen auf Zeit](GrumpyTempRoles)
- [Level & XP](GrumpyLeveling)
