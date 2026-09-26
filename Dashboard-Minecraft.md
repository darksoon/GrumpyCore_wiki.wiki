# Dashboard: Minecraft

> 🇬🇧 [English version](Dashboard-Minecraft-EN)

Die Seite **Verwalten → Minecraft** („Ob die Minecraft-Server laufen, wer gerade spielt und wie schnell sie antworten — regelmäßig neu abgefragt (Standard: alle 15 Sekunden).“) zeigt alle Minecraft-Server, die im [Minecraft-Modul](GrumpyMinecraft) eingetragen sind, und lässt dich sie – wenn eingerichtet – starten, stoppen und neu starten.

Benötigter Bereich: **Minecraft-Status**. Die Server und ihre Adressen trägst du unter **Module → Minecraft** ein ([Einstellungen](Dashboard-Settings)) – die Minecraft-Einstellungen dürfen seit 2.1.1 nur Administratoren und der Serverinhaber ändern.

Die Serverliste gibt es nur auf dem **Hauptserver**. Auf anderen Servern bleibt die Seite leer, weil die Konfiguration interne Adressen enthält.

## Was du siehst

Pro Server eine Karte:

| Angabe | Bedeutung |
|---|---|
| Name und Server-Icon | aus der Konfiguration bzw. vom Server geliefertes Icon |
| Adresse | die öffentliche Domain; Klick kopiert sie („kopiert“) |
| Status | **Online**, **Offline**, **Startet**, **Fährt herunter** oder **Unbekannt** |
| Spieler | online / maximal |
| Version | vom Server gemeldete Version |
| Ping | Antwortzeit in ms |
| MOTD | Nachricht des Tages |
| Spielerliste | die Namen, die der Server im Status mitliefert |

![Minecraft-Seite mit Serverstatus, Spielern und Power-Knöpfen](images/dashboard/minecraft.webp)

*Beispieldaten: Minecraft-Seite mit Serverstatus, Spielern und Power-Knöpfen*

Antwortet ein Server nicht, steht dort „Der Server antwortet gerade nicht.“ Ist kein Server eingetragen: „Keine Server konfiguriert (Minecraft-Modul).“

> **„Startet“ und „Fährt herunter“** gibt es nur mit einer Pelican-Verbindung. Ohne Panel-Schlüssel kennt Grumpy nur online/offline (per Server-List-Ping).

## Starten, Stoppen, Neustarten

Die Knöpfe **Starten**, **Stoppen** und **Neustarten** funktionieren nur, wenn alles zutrifft:

1. Du bist auf dem **Hauptserver**.
2. Du hast dort **Administrator** (oder bist Inhaber).
3. Eine **Pelican-Verbindung** ist eingerichtet: `pelican.url` und ein **Client-API-Schlüssel** des Panels, entweder als Umgebungsvariable `PELICAN_API_KEY` oder in `minecraft.yml` unter `pelican.apiKey`.
4. Der Server hat in der Konfiguration eine **Pelican-ID** (`servers[].pelicanId`).

Vor jeder Aktion fragt das Dashboard nach, z. B. „*Name* wirklich stoppen? Alle Spieler werden getrennt.“ Danach erscheint „Stoppbefehl an *Name* gesendet.“ Der Status aktualisiert sich mit dem nächsten Abfrage-Durchlauf.

Hinweise auf der Seite:

| Hinweis | Ursache |
|---|---|
| „Die Serversteuerung ist nicht eingerichtet. Hinterlege einen Pelican-Zugang in den Minecraft-Einstellungen.“ | kein Pelican-Schlüssel hinterlegt |
| „Nur Administratoren des Hauptservers dürfen Minecraft-Server steuern.“ | anderer Server oder kein Administrator |

Der Schlüssel wird im Einstellungs-Editor nie angezeigt, nur als „Gespeichert (verborgen)“ (siehe [Einstellungen](Dashboard-Settings#geheime-werte)). Jede Power-Aktion landet im [Audit-Log](Dashboard-Audit-Log).

## Häufige Probleme

**Alle Server „Unbekannt“ oder „Offline“, obwohl sie laufen** – `host`/`port` in `minecraft.yml` müssen aus Sicht des Bots erreichbar sein (bei Docker oft eine interne Adresse, nicht die öffentliche Domain). Siehe [Minecraft](GrumpyMinecraft).

**Knöpfe ausgegraut** – Siehe die vier Bedingungen oben. Fehlt nur die Pelican-ID beim Server, lehnt Grumpy die Aktion für diesen Server ab.

**Pelican meldet einen Fehler** – Der Schlüssel muss ein **Client**-Schlüssel mit Zugriff auf den Server sein, kein Application-Schlüssel.

## Siehe auch

- [Minecraft-Modul](GrumpyMinecraft)
- [Übersicht & Trends](Dashboard-Overview) – Minecraft-Kachel und Serverliste
