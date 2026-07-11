# Invites — Invite-Tracking, Rangliste & Rollen-Belohnungen

GrumpyInvites erkennt automatisch, welcher Invite-Link (auch der Server-Vanity-Link) für einen neuen Beitritt genutzt wurde, führt Buch pro Einlader und kann ab einer bestimmten Anzahl erfolgreicher Invites automatisch eine Rolle vergeben.

---

## Beispiel-Szenario (Schritt für Schritt)

Sven will wissen, wer seine aktivsten "Werber" sind, und ihnen dafür eine besondere Rolle geben — ganz ohne händisch mitzuzählen.

1. In `configs/modules/invites.yml` eine Belohnungsstufe eintragen (Rollen-ID vorher aus Discord kopieren — Rechtsklick auf die Rolle → "ID kopieren", Entwicklermodus muss dafür in Discord aktiviert sein):
   ```yaml
   rewardRoles:
     - invites: 5
       roleId: "123456789012345678"   # z.B. Rolle "🌟 Server-Booster-Werber"
   ```
   Danach `/invites reload`, damit die Änderung ohne Bot-Neustart greift.
2. Jonas erstellt einen eigenen Invite-Link über Discords Bordmittel (Kanal → Einladen) und teilt ihn.
3. Fünf neue Mitglieder treten über Jonas' Link bei. Der Bot erkennt das automatisch bei jedem Beitritt — nichts weiter zu tun.
4. Sobald der fünfte Beitritt zählt (nicht-fake, noch auf dem Server), vergibt der Bot **automatisch** die Rolle `🌟 Server-Booster-Werber` an Jonas.
5. Nachsehen, wie Jonas dasteht:
   ```
   /invites stats user:@Jonas
   ```
   → zeigt z.B. Gesamt: 5, Regulär: 5, Bonus: 0, Wieder verlassen: 0, Verdächtig: 0
6. Serverweite Bestenliste anzeigen:
   ```
   /invites leaderboard
   ```

**Sonderfall Giveaway-Gewinn:** Hat jemand einen Wettbewerb gewonnen und soll dafür 3 Extra-Invites bekommen, ohne dass er wirklich 3 Personen eingeladen hat:
```
/invites bonus user:@Jonas amount:3
```
Diese zählen genauso für die Rollen-Belohnung wie "echte" Invites.

---

## Aktivierung

In `configs/config.yml`:

```yaml
addons:
  invites: true
```

Beim ersten Start wird `configs/modules/invites.yml` erzeugt.

---

## invites.yml

```yaml
enabled: true

fakeThresholdDays: 7    # Accounts, die jünger als X Tage sind, zählen als "verdächtig" (fake)
logChannelId: ""         # Kanal für "X ist beigetreten, eingeladen von Y" Posts. "" = kein Log

rewardRoles: []
# Beispiel:
# rewardRoles:
#   - invites: 5
#     roleId: "123456789012345678"
#   - invites: 10
#     roleId: "234567890123456789"
```

| Feld | Default | Beschreibung |
|---|---|---|
| `fakeThresholdDays` | `7` | Account-Alter in Tagen, unterhalb dessen ein Join als "verdächtig" markiert wird |
| `logChannelId` | `""` | Optionaler Kanal für Beitritts-Logs. Leer = es wird nichts gepostet |
| `rewardRoles` | `[]` | Liste aus `invites` (Schwellenwert) + `roleId` — wird **nur vergeben, nie automatisch entzogen** |

---

## Wie die Zuordnung funktioniert

Der Bot merkt sich beim Start und bei jeder Invite-Erstellung/-Löschung einen Snapshot aller Server-Invites (Code, Ersteller, Nutzungszähler). Tritt ein neues Mitglied bei, vergleicht der Bot diesen Snapshot mit einer frischen Abfrage:

1. **Nutzungszähler eines bekannten Invites gestiegen** → dieser Invite wurde benutzt.
2. **Invite ist komplett verschwunden, hatte aber ein `maxUses`-Limit, das genau erreicht wurde** → Discord löscht Einmal-/Limit-Invites automatisch in dem Moment, in dem die letzte Nutzung verbraucht wird. Der Bot erkennt diesen Fall separat, weil dann kein "gestiegener Zähler" mehr sichtbar ist.
3. **Vanity-URL** (z.B. `discord.gg/minetechworld`) — wird separat über den eigenen Nutzungszähler der Vanity-URL verglichen.
4. **Nichts erkennbar** (z.B. Server-Discovery, Widget-Beitritt) → als "unbekannt" geloggt, zählt für niemanden.

Nach jedem Beitritt wird der Snapshot neu synchronisiert, damit sich über die Zeit kein Drift aufbaut. Treten mehrere Mitglieder im selben Moment bei, verarbeitet der Bot das nacheinander (nicht parallel) — sonst könnten zwei Beitritte versehentlich demselben Invite zugeordnet werden.

> **Bot-Beitritte werden nicht getrackt** — ein Bot wird über den OAuth2-„Bot einladen"-Flow hinzugefügt, das verbraucht nie einen normalen Server-Invite.

---

## "Verdächtige" (Fake) Joins

Ist der Discord-Account des neuen Mitglieds jünger als `fakeThresholdDays`, wird der Join als **fake** markiert. Fake-Joins:
- werden im Log separat gekennzeichnet
- **zählen nicht** für die Rangliste, `/invites stats` (regulär) oder Rollen-Belohnungen
- tauchen aber weiterhin in der `fake`-Statistik auf, damit Missbrauch (z.B. Alt-Account-Farming für Invite-Belohnungen) sichtbar bleibt

---

## Verlassen des Servers

Verlässt ein Mitglied den Server wieder, wird sein letzter offener Beitritts-Eintrag als "verlassen" markiert. Das:
- zählt in der `left`-Statistik des Einladers mit
- **entfernt keine bereits vergebene Rollen-Belohnung** — einmal vergebene Rollen bleiben, auch wenn der eingeladene User später wieder geht

---

## Commands

### `/invites stats [user]`

Zeigt die Invite-Statistik — eigene oder die eines anderen Mitglieds.

| Feld | Bedeutung |
|---|---|
| Gesamt | Regulär + Bonus (zählt für Rollen-Belohnungen) |
| Regulär | Erfolgreiche, nicht-fake Joins, die noch auf dem Server sind |
| Bonus | Manuell vergebene Bonus-Invites (siehe `/invites bonus`) |
| Wieder verlassen | Eingeladene Mitglieder, die den Server inzwischen verlassen haben |
| Verdächtig | Joins von Accounts, die jünger als `fakeThresholdDays` waren |

```
/invites stats
/invites stats user:@Jonas
```

**Berechtigung:** Jeder

---

### `/invites leaderboard [limit]`

Rangliste der besten Einlader, sortiert nach Gesamt (Regulär + Bonus).

| Option | Beschreibung |
|---|---|
| `limit` | Wie viele angezeigt werden (Standard 10, max. 25) |

```
/invites leaderboard
/invites leaderboard limit:5
```

**Berechtigung:** Jeder

---

### `/invites bonus <user> <amount>`

Vergibt (oder entfernt) manuelle Bonus-Invites — z.B. als Gewinn für ein Giveaway oder eine Sonderaktion. `amount` kann negativ sein, um Bonus-Invites wieder zu entziehen.

```
/invites bonus user:@Jonas amount:5
/invites bonus user:@Jonas amount:-2
```

**Berechtigung:** `Server verwalten` (Manage Guild)

---

### `/invites reload`

Lädt `invites.yml` neu, ohne den Bot neu zu starten.

```
/invites reload
```

**Berechtigung:** `Server verwalten` (Manage Guild)

---

## Rollen-Belohnungen

Sobald der **Gesamt**-Wert (Regulär + Bonus) eines Mitglieds einen in `rewardRoles` konfigurierten Schwellenwert erreicht, vergibt der Bot automatisch die zugehörige Rolle — geprüft direkt nach jedem erfolgreichen, nicht-fake Beitritt.

- Rollen werden **nur vergeben, nie automatisch entfernt** (auch nicht, wenn ein eingeladenes Mitglied später wieder geht) — analog zum Leveling-Modul.
- Mehrere Schwellenwerte sind erlaubt und werden **alle** vergeben, sobald erreicht (nicht nur der höchste) — z.B. bei `5` und `10` Invites bekommt ein User mit 12 Invites beide Rollen.
- Der Bot braucht `Rollen verwalten` und seine eigene Rolle muss in der Hierarchie **über** der Belohnungsrolle stehen, sonst wird sie stillschweigend übersprungen.

---

## Log-Beispiel

Mit gesetztem `logChannelId`:

```
📨 @NeuerUser ist beigetreten — eingeladen von @Jonas (Code `abc123`, jetzt 6 Invites)
📨 @VerdächtigerUser ist beigetreten — eingeladen von @Jonas (Code `abc123`, jetzt 7 Invites) ⚠️ (neuer Account — zählt nicht für Belohnungen)
📨 @AndererUser ist über den Vanity-Link beigetreten
📨 @NochEiner ist beigetreten — Einladung nicht ermittelbar (Discovery/Widget o.ä.)
```

---

## Berechtigungen

| Command | Berechtigung |
|---|---|
| `/invites stats` | Jeder |
| `/invites leaderboard` | Jeder |
| `/invites bonus` | Manage Guild |
| `/invites reload` | Manage Guild |

Für die automatische Zuordnung braucht der Bot die Berechtigung `Server verwalten` (um Invites einsehen zu können) und das Gateway-Intent `Server Invites` (bereits Teil der Standard-Bot-Einladung). Alle Commands sind nur auf Servern nutzbar (kein DM-Kontext).
