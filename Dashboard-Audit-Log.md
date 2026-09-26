# Dashboard: Audit-Log

> 🇬🇧 [English version](Dashboard-Audit-Log-EN)

Jede Änderung, die jemand über das Dashboard macht, wird protokolliert. So weißt du immer, **wer was wann** geändert hat.

## Wo die Einträge landen

| Ort | Was du dort siehst |
|---|---|
| Datenbank, Tabelle `DashboardAudit` | Dauerhaftes Protokoll: Server, Discord-ID und Name, Bereich, Ziel, Zusammenfassung (bis 1000 Zeichen), Zeitpunkt |
| Mod-Log-Kanal (`channels.mod-log`) | Embed **„🖥️ Dashboard-Änderung“** mit den Feldern **Von**, **Bereich** und **Änderung** |
| [Übersicht](Dashboard-Overview) → **Letzte Aktivität** | „*Name* hat im Dashboard *Ziel* geändert“ |

![„Letzte Aktivität“ mit Tickets, Moderation, Verlosungen und Dashboard-Änderungen](images/dashboard/audit-aktivitaet.webp)

*Beispieldaten: „Letzte Aktivität“ mit Tickets, Moderation, Verlosungen und Dashboard-Änderungen*

Das Embed landet nur im Mod-Log **desselben Servers**: Änderungen an einem anderen Server stehen in der Datenbank, erscheinen aber nicht im Mod-Log des Hauptservers (dort lesen andere Leute mit). Ist kein gültiger Mod-Log-Kanal gesetzt, entfällt nur das Embed – der Datenbank-Eintrag wird trotzdem geschrieben. Das Embed pingt niemanden.

Ein eigenes Audit-Log-Menü im Dashboard gibt es nicht. Ältere Einträge findest du im Mod-Log-Kanal oder direkt in der Datenbank.

## Was protokolliert wird

| Bereich (`action`) | Beispiele |
|---|---|
| `addon` | Modul an/aus |
| `settings` | Modul-Einstellungen – mit der Liste der geänderten Felder |
| `core` | Kanäle & Rollen |
| `dashboard-access` | Rollenregeln aktiviert/deaktiviert, Anzahl Rollen |
| `server-backup` | Backup exportiert, Import mit Anzahl erstellt/geändert/übersprungen/Fehler |
| `mod` | Moderationsaktionen aus der Fallhistorie (mit Fall-ID `P-…`) |
| `tickets` | übernommen, freigegeben, geschlossen, Mitglied hinzugefügt/entfernt, Panel neu gepostet |
| `roles` | Rolle angelegt, bearbeitet (mit geänderten Rechten), verschoben, gelöscht, an Mitglied gegeben/entzogen – siehe [Rollen](Dashboard-Roles) |
| `giveaway` | gestartet, vorzeitig beendet, neu ausgelost |
| `minecraft` | Power-Aktionen (Start, Stop, Neustart) |
| `leveling`, `temproles`, `invites`, `starboard`, `suggestions`, `birthdays`, `radio` | Aktionen der jeweiligen Mitglieder-Seiten; bei `radio` auch Sender angelegt, bearbeitet, gelöscht |
| `customcmd`, `triggers`, `embed`, `announcements`, `events`, `polls`, `rss`/`youtube`/`twitch`, `serverstats`, `reactionroles` | Anlegen, Ändern, Löschen, Senden unter [Inhalte & Automationen](Dashboard-Content) |

Moderationsaktionen erscheinen zusätzlich wie gewohnt im Mod-Log des Moderations-Moduls ([Moderation](GrumpyMod)).

## Maskierung geheimer Werte

Ändert jemand ein geheimes Feld (z. B. `pelican.apiKey`), steht im Protokoll nur der Feldname mit dem Zusatz **„(geheim)“** – nie der Wert. Auch im Browser werden solche Werte nie angezeigt, siehe [Einstellungen](Dashboard-Settings#geheime-werte).

## Beispiel

Ein Admin ändert im Einstellungs-Editor von **Moderation** den Anti-Spam-Schwellwert. Im Mod-Log erscheint:

> **🖥️ Dashboard-Änderung**
> **Von:** Sven · **Bereich:** settings · mod
> **Änderung:** autoMod.antiSpam.messages

## Siehe auch

- [Dashboard – Einstieg & Zugriff](Dashboard)
- [Backups & Logs](Backups-and-Logs)
