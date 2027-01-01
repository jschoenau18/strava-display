# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier festgehalten.
Format angelehnt an [Keep a Changelog](https://keepachangelog.com/de/1.0.0/),
Versionierung nach [Semantic Versioning](https://semver.org/lang/de/).

## [Unreleased]

## [1.3.1] - 2027-01-01

### Geändert

- Nur noch 4 statt 7 Strava-Anfragen pro Lauf: letzte Aktivitäten,
  Wochendiagramm und Monatskalender teilen sich eine Abfrage. Bei 10 Minuten
  Intervall lag der Pi vorher am Tageslimit von 1.000 Leseanfragen.
- `deploy/strava-dashboard.timer` und `deploy/strava-display-cycle.timer`
  liegen nicht mehr in Git, sondern werden nur noch von
  `deploy/render-timers.sh` erzeugt. Eigene Intervalle blockieren dadurch
  keine Auto-Updates mehr. Wurden die Dateien auf dem Pi schon verändert,
  ist einmalig ein Handgriff nötig (siehe README, "Automatisches Deployment
  neuer Releases").
- Zeitlimits gegen hängende Läufe: 30 Sekunden pro Strava-Anfrage,
  `TimeoutStartSec` in beiden Services (dafür die `.service`-Dateien neu nach
  `/etc/systemd/system/` kopieren + `daemon-reload`) und `timeout` in
  `deploy/update.sh`, damit auch ein hängendes Release zurückgerollt wird.

### Behoben

- Ein von Strava neu ausgegebenes Refresh-Token wird jetzt gespeichert.
  Bisher ging es verloren, danach war eine neue Anmeldung nötig.
- Nach dem Erneuern verwendet `main.py` sofort die neuen Tokens, statt im
  selben Lauf ein zweites Mal zu erneuern.
- Aktivitäten ohne Streams (z. B. manuell eingetragene) und Lücken in den
  Leistungsdaten lassen `main.py` nicht mehr abstürzen.
- `deploy/render-timers.sh` bricht nicht mehr ohne Meldung ab, wenn eine der
  Intervall-Variablen in `.env` fehlt, sondern nutzt die Standardwerte.
- Antwortet `git` beim Ermitteln des Versions-Labels zu langsam, erscheint
  `v?.?.?`, statt dass `main.py` abstürzt.

## [1.3.0] - 2026-09-08

### Hinzugefügt

- Schalter `STRAVA_DISPLAY_ROTATE_180` in `.env`: dreht das Bild um 180°,
  bevor es ans Panel geschickt wird, für Panels die auf dem Kopf montiert
  sind. Die gerenderten PNGs unter `output/` bleiben davon unberührt, nur
  was tatsächlich aufs Display geschickt wird ist betroffen.
- Update- und Seitenwechsel-Intervall jetzt über `.env` konfigurierbar
  (`STRAVA_UPDATE_INTERVAL_MIN`, Default `10`, und
  `STRAVA_DISPLAY_CYCLE_INTERVAL_MIN`, Default `2`). Da systemd-Timer ihr
  `OnUnitActiveSec` nicht selbst aus einer `.env` lesen können, generiert
  das neue `deploy/render-timers.sh` die `.timer`-Dateien aus Vorlagen
  (`deploy/*.timer.template`); nach einer Änderung der Intervalle also
  `render-timers.sh` laufen lassen und die `.timer`-Dateien neu nach
  `/etc/systemd/system/` kopieren + `daemon-reload`.

## [1.2.1] - 2026-09-05

### Behoben

- Die in 1.2.0 dokumentierte Behebung des `GIT_SSH_COMMAND`-Quotings in
  `strava-update.service` griff dort noch nicht wirklich – der Wert stand
  weiterhin ohne Anführungszeichen in der Unit-Datei. Jetzt korrekt
  gequotet (`Environment="GIT_SSH_COMMAND=..."`), damit der nächtliche
  Auto-Update-Timer den Deploy-Key zuverlässig verwendet.

## [1.2.0] - 2026-09-05

### Hinzugefügt

- Dark Mode (`STRAVA_DARK_MODE=1` in `.env`): schwarzer statt weißer
  Hintergrund, Text/Linien/Icons/Logo in Weiß statt Schwarz; Strava-Orange
  und die übrigen Akzentfarben der Palette bleiben unverändert.
- Persistentes Log (`strava-display.log`) für beide systemd-Services, mit
  Zeitstempel-Header pro Lauf; `deploy/strava-display.logrotate` hält
  jeweils höchstens den aktuellen plus den letzten Tag vor.
- Failsafe in `display/eink.py`: prüft vor dem Panel-Zugriff, ob
  `/dev/spidev*` existiert, und bricht mit einer klaren Fehlermeldung ab,
  statt bei nicht aktiviertem SPI unbegrenzt auf den BUSY-Pin zu warten.

### Geändert

- Der manuelle Testlauf-Befehl für `main.py` in der README nutzt jetzt
  denselben `flock` wie die systemd-Units, um Races mit einem parallel
  laufenden Timer-Job zu vermeiden.

### Behoben

- Dashboard-PNGs und der Wetter-Standort-Cache werden jetzt atomar
  geschrieben (Temp-Datei + `replace()`), damit ein gleichzeitiger
  Lesevorgang (z. B. `display_cycle.py` während eines manuellen, nicht
  geflockten `main.py`-Testlaufs) nie eine unvollständige Datei erwischt
  (`PIL.UnidentifiedImageError` bzw. `json.JSONDecodeError`).
- Ein defekter/leerer Wetter-Standort-Cache wird beim Lesen abgefangen
  statt den gesamten Lauf abzubrechen.
- `strava-update.service` setzte den Deploy-Key nicht: `Environment=GIT_SSH_COMMAND=ssh -i ... -o ...`
  war ohne Anführungszeichen angegeben, wodurch systemd den Wert am
  Leerzeichen in mehrere ungültige Einzel-Zuweisungen zerlegte
  (`GIT_SSH_COMMAND` landete nur bei `ssh`, ohne `-i <key>`) – der
  nächtliche Auto-Update-Timer schlug dadurch mit
  `git@github.com: Permission denied (publickey)` fehl.

## [1.1.0] - 2026-08-31

### Hinzugefügt

- Zweite Dashboard-Seite (Tabelle der letzten Aktivitäten + Monats-Kalender),
  im Wechsel mit Seite 1 über `display_cycle.py` (alle 2 Minuten) angezeigt.
- Schalter `STRAVA_SHOW_PAGE2` in `.env`, um Seite 2 komplett zu deaktivieren.
- Seite 1 zeigt links vom Titel ein Icon der Aktivitätsart (Rennrad/MTB/Lauf);
  zu lange Titel werden mit „…“ gekürzt.
- Eigene Kennzahlen für Läufe auf Seite 1: Distanz, Pace (min/km),
  Durchschnittspuls (neues Herz-Icon).
- Leistungs-Chips auf Seite 1 entfallen, wenn keine Power-Daten vorliegen (Lauf
  oder Ride ohne Power-Meter) – die Routen-Karte bekommt den freigewordenen
  Platz.
- Seiten-Indikator unten mittig, auf beiden Seiten an derselben Höhe
  ausgerichtet (unterer Rand der Höhengrafik von Seite 1).

### Geändert

- GPIO-Zugriff (Panel-Push) aus `main.py` in ein eigenes Skript
  `display_cycle.py` mit eigenem systemd-Timer `strava-display-cycle.timer`
  (alle 2 Minuten) ausgelagert; `main.py` rendert nur noch die PNGs.
- `deploy/update.sh` pullt nur noch echte `vX.Y.Z`-Release-Tags (keine
  `-pre`-Vorabversionen) und stößt nach dem Deploy zusätzlich
  `display_cycle.py` an, um das Panel sofort zu aktualisieren.

### Behoben

- Automatisches nächtliches Update (`strava-update.timer`) lief wegen
  fehlender Git-Auth-Konfiguration auf dem Pi nicht zuverlässig.

## [1.0.0] - 2026-08-25

### Hinzugefügt

- Automatisches nächtliches Deployment neuer Git-Tags auf dem Pi
  (`strava-update.timer` + `deploy/update.sh`) inklusive automatischem
  Rollback auf den letzten funktionierenden Tag bei Fehlern.
- Versions-Label im Dashboard (`backend/version.py`, aus dem aktuellen
  Git-Tag).
- `flock`-Sperre um alle E-Paper-GPIO-Zugriffe, um Abstürze durch
  gleichzeitige Läufe zu verhindern.

### Geändert

- Dokumentation für manuelle Git-Befehle (Deploy-Key-Auth) auf dem Pi
  ergänzt.

### Behoben

- Veraltete `Image.getdata`/`putdata`-Aufrufe in `image_cleanup` durch
  aktuelle Pillow-API ersetzt.

## [0.2.0] - 2026-08-24

### Hinzugefügt

- Wetter-Header (Temperatur, Wind, Niederschlagsprognose über Open-Meteo).
- Kudos-Anzeige, Höhenprofil-Grafik mit Anstiegs-Markierung, Wochen-Distanz-
  Balkendiagramm.
- Anzeige von Leistungsdaten (Durchschnittsleistung etc.).
- Fallback-Bild, falls keine Aktivitätsdaten gelesen werden können.

### Geändert

- Icons vergrößert, Höhenskala verschoben, Farbverlauf für Höhen-/
  Routen-Grafik angepasst.
- Update-Intervall auf 10 Minuten erhöht.

### Entfernt

- Erfundene „Best Powers“-Kennzahl entfernt (keine echten Daten dafür
  vorhanden).

## [0.1.0] - 2026-08-23

### Hinzugefügt

- Erste lauffähige Version: Strava-OAuth-Anbindung, Grundlayout des
  Dashboards (`GUIBox`, Dithering für die 6-Farb-Palette), Roboto-Fonts und
  Strava-Logo, `display/eink.py`-Treiber-Wrapper.

[Unreleased]: https://github.com/jschoenau18/strava-display/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/jschoenau18/strava-display/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/jschoenau18/strava-display/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/jschoenau18/strava-display/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/jschoenau18/strava-display/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/jschoenau18/strava-display/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jschoenau18/strava-display/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/jschoenau18/strava-display/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jschoenau18/strava-display/releases/tag/v0.1.0
