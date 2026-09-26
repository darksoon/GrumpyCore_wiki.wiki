# Dashboard: Mitglieder

> 🇬🇧 [English version](Dashboard-Member-Profiles-EN)

Seit Version 2.2.0 gibt es unter **Mitglieder & Moderation → Mitglieder** eine durchsuchbare Mitgliederliste und zu jeder Person ein **Profil** mit allem, was Grumpy über sie weiß.

> „Alle Mitglieder des Servers. Klick auf eine Person öffnet ihr Profil mit allem, was Grumpy über sie weiß.“

Die Seite gibt es auf **jedem** Server, die Daten sind je Server getrennt.

## Wer darf das sehen?

- Für Liste und Profil brauchst du den Bereich **Mitgliederprofile** (`members`) mit mindestens „Lesen“ ([Dashboard-Zugriff](Dashboard#dashboard-zugriff-bereichsrechte)). Ohne Rollenregeln haben ihn Inhaber, Administratoren und Mitglieder mit „Server verwalten“.
- **Die Abschnitte im Profil folgen deinen anderen Bereichsrechten.** Ein Abschnitt erscheint nur, wenn du den zugehörigen Bereich mindestens lesen darfst – sonst steht dort „Für diesen Abschnitt fehlt dir der Dashboard-Zugriff.“ Das Profil ist also keine Hintertür zu Fällen oder Tickets.
- **Rollen im Profil ändern** geht nur mit „Rollen verwalten: Bearbeiten“ und nach den Regeln aus [Dashboard: Rollen](Dashboard-Roles).

## Mitgliederliste

- Suchfeld „Name, Nutzername oder ID …“: findet Anzeige- und Nutzernamen ab zwei Buchstaben oder eine komplette ID. Auch Mitglieder, die Grumpy gerade nicht im Speicher hat, werden über Discord gefunden.
- Spalten: **Mitglied** (Avatar, Anzeigename, Nutzername, ggf. Abzeichen **Bot** oder „Timeout bis …“), **Höchste Rolle**, **Beigetreten**.
- Sortiert nach Anzeigename, 50 pro Seite.
- Findet die Suche niemanden: „Niemand gefunden. Tipp: Die Suche findet Anzeige- und Nutzernamen ab zwei Buchstaben, oder eine komplette ID.“

![Mitgliederliste mit höchster Rolle und Beitrittsdatum](images/dashboard/mitglieder.webp)

*Beispieldaten: Mitgliederliste mit höchster Rolle und Beitrittsdatum*

## Das Profil

Ein Klick auf eine Person – in der Liste oder auf einen Namen irgendwo im Dashboard – öffnet das Profil. **Zurück zur Liste** führt zurück.

![Mitgliederprofil mit Rollen, Level, Einladungen, Fällen und Tickets](images/dashboard/mitgliederprofil.webp)

*Beispieldaten: Mitgliederprofil mit Rollen, Level, Einladungen, Fällen und Tickets*

### Kopf

Profilbild, Banner und Akzentfarbe (falls gesetzt), Anzeigename, Abzeichen wie **Gebannt** oder „Im Timeout bis …“ und die Eckdaten:

| Angabe | Bedeutung |
|---|---|
| Nutzername | Discord-Nutzername |
| ID | Discord-ID |
| Konto erstellt | Datum mit „vor N Tagen“ – hilft bei der Einschätzung neuer Konten |
| Beigetreten | Beitritt zum Server, mit „vor N Tagen“ |
| Server-Spitzname | falls gesetzt |
| Boostet seit | falls die Person boostet |

Hinweise darunter: „Diese Person ist nicht (mehr) auf dem Server.“ (bei Bann mit Grund – den Bann-Status siehst du nur mit Zugriff auf „Moderation und Fälle“) oder „Hat die Server-Regeln noch nicht bestätigt“.

### Abschnitte

| Abschnitt | Inhalt | Nötiger Bereich |
|---|---|---|
| **Rollen** | alle Rollen der Person; entfernen und hinzufügen, siehe unten | ansehen immer, ändern mit „Rollen verwalten: Bearbeiten“ |
| **Level & XP** | Level, Gesamt-XP, Platz in der Rangliste, Fortschrittsbalken bis zum nächsten Level | Levelsystem |
| **Einladungen** | eingeladen von (Person und Einladungscode) sowie eigene Zahlen: gezählt (geblieben + Bonus), verdächtig neu, wieder gegangen | Einladungen |
| **Fälle** | Anzahl je Art und die letzten 10 Fälle mit Moderator; Link **Alle Fälle ansehen** öffnet die [Fallhistorie](Dashboard-Members#fallhistorie) gefiltert auf die Person | Moderation und Fälle |
| **Tickets** | die letzten 10 Tickets der Person mit Status | Tickets |
| **Rollen auf Zeit** | laufende befristete Rollen mit „bis …“ | Temporäre Rollen |
| **Geburtstag** | eingetragener Tag und Monat | Geburtstage |

Kann „Eingeladen von“ nicht ermittelt werden, steht dort „Nicht feststellbar (Vanity-Link, Discovery oder vor dem Tracking beigetreten)“. Ohne Fälle: „Keine Einträge — eine weiße Weste.“

### Rollen im Profil

- Das **×** an einer Rolle entzieht sie nach Rückfrage („„*Rolle*“ von *Person* entfernen?“).
- Das Auswahlfeld **Rolle geben …** zeigt nur Rollen, die du vergeben darfst: „Es erscheinen nur Rollen, die du selbst vergeben darfst (unter deiner höchsten Rolle, ohne Team-Rechte — außer du bist Administrator).“ Rollen mit Dashboard-Zugriff und verwaltete Rollen tauchen dort nie auf.

Jede Änderung landet im [Audit-Log](Dashboard-Audit-Log) und im Discord-Audit-Log.

## Namen statt IDs – überall

Mit 2.2.0 zeigt das ganze Dashboard Namen und Avatare statt nackter IDs:

- Fehlende Mitglieder lädt Grumpy vor dem Anzeigen gebündelt nach.
- **Ehemalige** (Person hat den Server verlassen) erscheinen ausgegraut mit dem Abzeichen **ehemalig**; im Tooltip steht „Nicht mehr auf dem Server“.
- Lässt sich eine ID gar nicht mehr auflösen, steht dort „Unbekannter Nutzer“ – die ID siehst du im Tooltip.
- Jeder Name ist ein Link auf das Profil.

## Beispiele

### Szenario: Neues Mitglied überprüfen

Jemand fällt im Chat auf. In **Mitglieder** den Namen suchen, Profil öffnen: **Konto erstellt** vor 2 Tagen, **Eingeladen von** unbekannt, bei **Fälle** schon eine Verwarnung. Über **Alle Fälle ansehen** geht es direkt in die Fallhistorie, dort kannst du einen Timeout setzen.

### Szenario: Supporter mit eingeschränkter Sicht

Die Rolle „Supporter“ hat **Mitgliederprofile: Lesen** und **Tickets: Lesen**, aber keinen Zugriff auf „Moderation und Fälle“. Im Profil sehen Supporter die Tickets einer Person, der Abschnitt **Fälle** zeigt nur „Für diesen Abschnitt fehlt dir der Dashboard-Zugriff.“

## Häufige Probleme

**Menüpunkt „Mitglieder“ fehlt** – Dir fehlt der Bereich „Mitgliederprofile“.

**Abschnitt zeigt „Für diesen Abschnitt fehlt dir der Dashboard-Zugriff.“** – Absicht: Dir fehlt der Bereich dieses Abschnitts (siehe Tabelle).

**„Diese Person kennt Discord nicht.“** – Die ID gehört zu keinem Discord-Konto (Tippfehler oder gelöschtes Konto).

**Kein Auswahlfeld „Rolle geben …“** – Dir fehlt „Rollen verwalten: Bearbeiten“ oder das Recht „Rollen verwalten“ in Discord, oder die Person ist nicht mehr auf dem Server.

## Siehe auch

- [Dashboard: Rollen](Dashboard-Roles)
- [Dashboard: Mitglieder & Moderation](Dashboard-Members)
- [Rechtemodell](Permissions)
