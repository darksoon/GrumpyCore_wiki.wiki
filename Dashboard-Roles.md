# Dashboard: Rollen

> 🇬🇧 [English version](Dashboard-Roles-EN)

Seit Version 2.2.0 verwaltest du die Rollen deines Discord-Servers direkt im Dashboard: ansehen, anlegen, bearbeiten, verschieben, löschen und an Mitglieder geben oder entziehen. Du findest die Seite unter **Mitglieder & Moderation → Rollen**.

> „Rollen des Servers ansehen, anlegen, bearbeiten und an Mitglieder vergeben. Es gelten dieselben Regeln wie in Discord: Du kannst nur Rollen unter deiner eigenen höchsten Rolle ändern.“

Die Seite gibt es auf **jedem** Server, auf dem Grumpy ist. Es gibt keinen Slash-Befehl dafür – das Dashboard spricht direkt mit Discord.

## Wer darf was?

Zwei Dinge müssen zusammenkommen:

1. **Bereich „Rollen verwalten“** (`roles`) unter [Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte): „Lesen“ zeigt die Liste, für Änderungen brauchst du „Bearbeiten“. Ohne Rollenregeln haben Inhaber, Administratoren und Mitglieder mit „Server verwalten“ den Bereich automatisch.
2. **Deine echten Discord-Rechte.** Das Dashboard erlaubt dir nie mehr als Discord selbst. Hast du kein „Rollen verwalten“, siehst du „Du kannst die Rollen nur ansehen. Zum Ändern brauchst du in Discord das Recht „Rollen verwalten“.“

Fehlt **Grumpy** das Recht „Rollen verwalten“, steht oben „Grumpy fehlt das Recht „Rollen verwalten“ — ohne das kann hier nichts geändert werden.“

## Die Regeln

Grumpy prüft jede Aktion mit deinen aktuellen Rechten und deiner Rollenposition – im Browser werden nur die Knöpfe angeboten, die auch durchgehen würden:

| Regel | Was sie bedeutet |
|---|---|
| **Unter deiner höchsten Rolle** | Du kannst nur Rollen ändern, löschen oder vergeben, die unter deiner eigenen höchsten Rolle liegen. Verschieben geht nur auf Positionen unter deiner höchsten Rolle. Der Serverinhaber ist ausgenommen. |
| **Unter Grumpys höchster Rolle** | Grumpy führt die Änderung aus – also muss die Rolle (und ihre neue Position) auch unter **Grumpys** höchster Rolle liegen. |
| **Nur eigene Rechte vergeben** | Einer Rolle kannst du nur Rechte hinzufügen, die du selbst hast („Du kannst nur Rechte vergeben, die du selbst hast.“). Wegnehmen geht immer. |
| **Team-Rechte nur für Administratoren** | Rechte wie Administrator, Server verwalten, Rollen verwalten, Kanäle verwalten, Webhooks verwalten, Nachrichten verwalten, Bannen, Kicken, Timeout vergeben und @everyone erwähnen darf nur ein **Administrator** (oder der Inhaber) hinzufügen – auch wenn du sie einzeln hast. Rollen mit solchen Rechten darf auch nur ein Administrator an Mitglieder geben. |
| **Dashboard-Rollen wie Team-Rollen** | Rollen, die unter **Dashboard-Zugriff** eingetragen sind, geben Zugriff aufs Dashboard. Sie zählen deshalb als gefährlich: Ihre Rechte ändern und sie vergeben dürfen nur Administratoren. |
| **Verwaltete Rollen sind schreibgeschützt** | Rollen von Integrationen und Bots (inkl. Booster-Rolle) lassen sich weder ändern noch löschen noch vergeben. |
| **@everyone** | Nur die Rechte sind änderbar – kein Name, keine Position, nicht löschbar, nicht vergebbar. |

Rechte, die das Dashboard nicht zur Bearbeitung anbietet, bleiben beim Speichern unverändert erhalten.

## Die Rollenliste

Alle Rollen stehen von oben (höchste Position) nach unten. Pro Rolle siehst du:

- Farbpunkt, Symbol (falls gesetzt), Name, Position (`#12`), Mitgliederzahl sowie „separat angezeigt“ und „erwähnbar“, falls zutreffend.
- Abzeichen: **Bot** bzw. **Integration** (verwaltete Rolle), **Dashboard-Zugriff** („Diese Rolle gibt Zugriff aufs Web-Dashboard und zählt deshalb wie eine Team-Rolle.“), **Team-Rechte** („Diese Rolle hat Rechte wie Bannen, Rollen verwalten oder Server verwalten. Vergeben und ändern dürfen sie nur Administratoren.“).
- Ein **Schloss**, wenn die Rolle über deiner oder Grumpys höchster Rolle liegt – „nur ansehen“.
- Knöpfe für **Mitglieder**, **Position** (Zahl eingeben, **Verschieben**), **Bearbeiten** (Stift) und **Löschen** (Papierkorb) – jeweils nur, wenn du die Aktion ausführen darfst.

![Rollenliste mit Hinweisen auf Team-Rechte und Dashboard-Zugriff](images/dashboard/rollen.webp)

*Beispieldaten: Rollenliste mit Hinweisen auf Team-Rechte und Dashboard-Zugriff*

Über der Liste steht: „Höhere Position = mehr Gewicht: Wer eine höhere Rolle hat, kann Mitglieder mit niedrigeren Rollen verwalten. Grumpy steht auf *N*.“

## Rolle anlegen

1. **Neue Rolle** klicken.
2. Ausfüllen:

| Feld | Bedeutung |
|---|---|
| Name | 1–100 Zeichen |
| Farbe | Farbe des Namens in der Mitgliederliste. Schwarz (`#000000`) heißt „keine Farbe“. |
| In der Mitgliederliste separat anzeigen | Mitglieder mit dieser Rolle stehen in der Seitenleiste in einer eigenen Gruppe. |
| Von allen erwähnbar (@Rolle) | Aus: Nur wer „@everyone erwähnen“ darf, kann diese Rolle anpingen. |
| Rechte | nach Gruppen (Allgemein, Mitglieder, Text, Sprache, Events, Erweitert), jedes mit deutscher Erklärung. Rot markierte Rechte sind Team-Rechte. |

3. **Rolle anlegen**. Discord legt neue Rollen immer ganz unten an – danach bei Bedarf **Verschieben**.

## Rolle bearbeiten

Über den Stift änderst du Name, Farbe, Anzeige, Erwähnbarkeit, Rechte und – ab Server-Boost-Stufe 2 – ein **Symbol (Emoji)** neben dem Namen („Rollen-Symbole gibt es erst ab Server-Boost-Stufe 2.“). Es gelten die Regeln oben; ohne Änderung wird nichts gespeichert.

![Dialog „Rolle bearbeiten“ mit Rechtegruppen](images/dashboard/rollen-bearbeiten.webp)

*Beispieldaten: Dialog „Rolle bearbeiten“ mit Rechtegruppen*

## Rolle verschieben

Neue Position als Zahl eintragen und **Verschieben**. Die Position muss mindestens 1 sein und unter deiner und Grumpys höchster Rolle liegen („Die neue Position muss unter deiner und Grumpys höchster Rolle liegen.“).

## Rolle löschen

Papierkorb klicken und bestätigen: „„*Rolle*“ wirklich löschen? *N* Mitglieder verlieren sie sofort. Das lässt sich nicht rückgängig machen.“

## Mitglieder zuweisen

Das Personen-Symbol öffnet **Mitglieder mit „*Rolle*“**:

- Liste der Mitglieder mit dieser Rolle, alphabetisch (bei sehr großen Rollen die ersten 500: „Zeigt die ersten 500 von *N*.“). Ein Klick auf einen Namen öffnet das [Mitgliederprofil](Dashboard-Member-Profiles).
- Oben ein Mitglied suchen und mit **+** hinzufügen, in der Liste mit **entfernen** wieder wegnehmen.

Beides geht nur, wenn du die Rolle vergeben darfst (siehe Regeln). Rollen geben und entziehen kannst du auch direkt im [Mitgliederprofil](Dashboard-Member-Profiles#rollen-im-profil).

## Protokoll

Jede Aktion landet im [Audit-Log](Dashboard-Audit-Log) (Aktion `roles`, z. B. „Rolle angelegt: VIP“, „VIP: Rechte +ManageMessages“, „VIP gegeben an Mira“) und im Discord-Audit-Log des Servers mit dem Grund „Web-Dashboard: *dein Name*“. Schreibende Aktionen sind auf 30 pro Minute begrenzt.

## Beispiele

### Szenario: Event-Rolle für das Team anlegen

1. **Neue Rolle** → Name „Event-Team“, Farbe `#f1c40f`, „separat anzeigen“ an, Rechte: „Events erstellen“, „Events verwalten“.
2. **Rolle anlegen** – sie steht ganz unten.
3. Position eintragen (z. B. direkt unter „Moderator“) und **Verschieben**.
4. Personen-Symbol → Mitglieder hinzufügen.

### Szenario: Supporter darf Rollen verteilen

Die Rolle „Supporter“ hat in Discord „Rollen verwalten“ und im Dashboard-Zugriff **Rollen verwalten: Bearbeiten**. Supporter können dann Rollen **unter** „Supporter“ vergeben, etwa „Verifiziert“ oder „Event-Gewinner“. Rollen mit Team-Rechten, Dashboard-Rollen und alles über „Supporter“ bleiben für sie gesperrt.

## Häufige Probleme

**Nur ansehen, keine Knöpfe** – Dir fehlt in Discord „Rollen verwalten“ oder im Dashboard „Rollen verwalten: Bearbeiten“.

**Schloss bei einer Rolle** – Sie liegt auf oder über deiner höchsten Rolle oder über Grumpys höchster Rolle. Grumpys Rolle in den Servereinstellungen nach oben ziehen bzw. jemanden mit höherer Rolle fragen.

**„Team-Rechte (…) dürfen nur Administratoren vergeben.“** – Du wolltest ein Team-Recht hinzufügen, eine Rolle mit Team-Rechten vergeben oder eine Dashboard-Rolle ändern. Das geht nur als Administrator.

**„Diese Rolle gehört zu einer Integration oder einem Bot …“** – Verwaltete Rollen lassen sich nur über die jeweilige Integration ändern.

**„Discord hat … abgelehnt.“** – Discord selbst hat die Änderung verweigert, z. B. wegen eines Limits (max. 250 Rollen) oder weil sich die Hierarchie inzwischen geändert hat. Seite neu laden und erneut versuchen.

## Siehe auch

- [Dashboard: Mitglieder](Dashboard-Member-Profiles)
- [Rechtemodell](Permissions)
- [Dashboard – Einstieg & Zugriff](Dashboard)
