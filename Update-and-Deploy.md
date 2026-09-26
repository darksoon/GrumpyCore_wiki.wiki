# Update & Deploy

> 🇬🇧 [English version](Update-and-Deploy-EN)

So bringst du eine neue Grumpy-Version sicher in Betrieb. Die Schritte gelten für jeden Installationsweg; die Besonderheiten für Pelican stehen darunter.

## Kurzfassung

1. **Sichern:** Datenbank und `configs/` kopieren ([Backups & Logs](Backups-and-Logs)).
2. **Code holen:** `git pull` bzw. neue Dateien hochladen.
3. **Abhängigkeiten:** `npm ci`
4. **Optional prüfen:** `npm test`
5. **Commit merken** (nur ohne `.git` am Bauort): `git rev-parse --short HEAD > BUILD_COMMIT`
6. **Bauen:** `npm run build`
7. **Datenbankschema:** `npm run db:push`
8. **Neu starten** – immer, auch wenn sich „nur“ die Dashboard-Oberfläche geändert hat.
9. **Prüfen:** Konsole, `/botstatus`, Dashboard (siehe unten).

`config.yml` und die Modul-YAMLs musst du nach einem Update nicht anfassen: [Auto-Heal](Configuration#auto-heal) ergänzt neue Schalter und Felder beim Start.

## Warum immer neu starten?

- **Module und Befehle** werden nur beim Start geladen.
- **Dashboard-Oberfläche:** Der eingebaute Webserver merkt sich die Dateinamen unter `assets/` beim Start. Jeder UI-Build erzeugt neue Dateinamen (mit Hash). Ohne Neustart beantwortet der Server Anfragen nach den neuen `.js`/`.css`-Dateien mit der HTML-Startseite – der Browser verwirft sie und **die Seite bleibt weiß**.

## Versionsanzeige und `BUILD_COMMIT`

Unten links im Dashboard stehen Version (aus `package.json`) und Commit. Den Commit liest der UI-Build aus Git. Baust du an einem Ort **ohne `.git`** (z. B. im Pelican-Volume), schreib ihn vorher in die Datei `BUILD_COMMIT`:

```bash
git rev-parse --short HEAD > BUILD_COMMIT   # im Git-Checkout ausführen, Datei mitkopieren
```

Fehlt beides, zeigt das Dashboard nur die Version. Damit der Build die Version lesen kann, müssen `package.json`, `package-lock.json` und der Ordner `dashboard-ui/` (ohne `node_modules`) am Bauort liegen.

## Pelican: typischer Ablauf

1. Im Git-Checkout bauen und testen: `npm ci`, `npm test`, `npm run build`.
2. Datenbank-Datei sichern.
3. `BUILD_COMMIT` erzeugen (siehe oben).
4. Dateien ins Server-Volume übertragen (SFTP, `rsync` …). **Nicht** mitkopieren bzw. nicht löschen: `node_modules`, `.git`, `configs/`, `logs/`, die Datenbankdatei(en) und `.env`. Danach Dateibesitzer auf den Container-Benutzer setzen.
5. Server im Panel **neu starten**. Der Startbefehl führt automatisch aus:
   - `npm ci --omit=dev`, wenn `package-lock.json` neuer ist als `node_modules`,
   - `npm run db:push` (Schema anwenden, Prisma-Client erzeugen),
   - `node build/index.js`.
6. Warten, bis die Konsole `Grumpy Bot is ready.` zeigt.

> Wenn im Volume selbst gebaut wird (Quellcode statt fertigem `build/`), gehört `BUILD_COMMIT` vor den Build ins Volume.

## Nach dem Deploy prüfen

| Prüfung | Erwartung |
|---|---|
| Konsole | `Grumpy Bot is ready.` und die Setup-Status-Tabelle ohne unerwartete ❌ |
| Startbanner in der Konsole | `GrumpyCore v<neue Version>` |
| `/botstatus` | alle gewünschten Module aktiv |
| `GET <publicUrl>/api/health` | `{"ok":true,"ready":true}` |
| Dashboard-Assets | `index.html` laden, die darin verlinkten `assets/*.js` und `*.css` einzeln abrufen: Inhaltstyp muss `application/javascript` bzw. `text/css` sein, Größe plausibel – **nicht nur auf HTTP 200 achten** |
| Dashboard im Browser | Login-Seite erscheint, unten links Version + Commit |

## Versionierung

Grumpy nutzt [SemVer](https://semver.org/lang/de/):

| Stelle | Wann |
|---|---|
| Patch (`2.1.x`) | Fehlerbehebungen |
| Minor (`2.x.0`) | neue Funktionen |
| Major (`x.0.0`) | Änderungen, die bestehende Configs oder Abläufe brechen |

Die Version steht in `package.json`, jede Änderung kommt in `CHANGELOG.md`. Siehe [Changelog](Changelog).

## Herunterfahren

Grumpy fährt bei **SIGTERM** (Pelican „Stop“, `docker stop`, `systemctl stop`) und **SIGINT** (Strg+C) sauber herunter: Hintergrundjobs stoppen, Radio trennen, Dashboard schließen, Datenbank trennen. Dauert das länger als **10 Sekunden**, wird der Prozess hart beendet. Ein zweites Signal beendet sofort.

In einer Konsole mit TTY (z. B. Pelican) gehen auch die Eingaben `stop`, `exit` oder `quit`; `help` bzw. `?` listet sie auf.

## Siehe auch

- [Installation](Installation)
- [Backups & Logs](Backups-and-Logs)
- [Fehlersuche](Troubleshooting)
- [Changelog](Changelog)
