# Changelog

All notable changes to this project are documented in this file.


## [2026.12.0] - 2026-12-31

### Features
- show the clock time next to the minutes (#36)


## [2026.10.9] - 2026-10-30

### Fixes
- address review findings across client, server, web UI and CI (#26)


## [2026.10.8] - 2026-10-30

### Features
- show when a tapped vehicle reaches your position (#25)


## [2026.10.7] - 2026-10-21

### Fixes
- bump certifi for emSign CA removal (#24)


## [2026.10.6] - 2026-10-14

### Fixes
- ship tzdata instead of guessing the time zone (#23)


## [2026.10.5] - 2026-10-14

### Other
- Read the HAFAS AID at runtime instead of shipping it; mark UI as unofficial (#22)


## [2026.10.4] - 2026-10-14

### Fixes
- drop delays from vehicles tied to the wrong trip (#20)


## [2026.10.3] - 2026-10-14

### Features
- add project icon, logo and social preview (#21)


## [2026.10.2] - 2026-10-14

### Other
- perf(history): serve stats from an hourly summary table (#19)


## [2026.10.1] - 2026-10-10

### Other
- ci: notify kvb-ha-map from the release workflow with the release version (#18)


## [2026.10.0] - 2026-10-02

### Features
- loading spinners, stats cache and faster default windows (#17)


## [2026.9.10] - 2026-09-28

### Features
- hover/tap tooltips for punctuality chart and heatmap (#16)


## [2026.9.9] - 2026-09-27

### Other
- ci(release): keep uv.lock version in sync with pyproject.toml (#15)


## [2026.9.8] - 2026-09-27

### Features
- line filter, hour-of-day heatmap and consistent punctuality (#14)


## [2026.9.7] - 2026-09-26

### Fixes
- correct departure countdowns and board labels (#13)


## [2026.9.6] - 2026-09-26

### Fixes
- self-heal corrupt SQLite DB and persist it in /data (#12)


## [2026.9.5] - 2026-09-19

### Fixes
- keep status bar clear of mobile filter panel (#11)


## [2026.9.4] - 2026-09-19

### Fixes
- preserve last commit line when building changelog entries (#10)


## [2026.9.3] - 2026-09-19

### Features

- redesign web UI and fix stale dashboard data (#9)

## [2026.9.2] - 2026-09-19

### Features

- bring the map/departures/dashboard HTTP server back into this repo (#8)

## [2026.9.1] - 2026-09-19

### Features

- automated CalVer release pipeline, changelog, and branch/commit conventions (#7)

## [2026.9.0] - 2026-09-18

### Features

- Initial KVB HAFAS client: `find_stops()`, `station_board()`, `journey_details()`, `nearby_stops()`, `service_alerts()` (HimSearch), `trip_search()` (TripSearch)
- Interactive CLI mit `questionary`/`rich`, Menüs für Departures, Trips, Alerts, Geo-Suche, Netzwerkinfos
- Live-Fahrzeugkarte (Web-UI) mit Echtzeitpositionen, Verspätungen, Linienfarben und detaillierter Zuggeometrie (OpenStreetMap für DB-Produkte)
- Soll-Fahrplan-Erfassung in SQLite für Taktungsanalysen (`timetable/`)
- API-Dokumentation mit Swagger UI und OpenAPI-Spec (`docs/API.md`, `docs/openapi.yaml`)
- Batching von Journey-Requests zur Reduktion der API-Calls
- CI-Workflow, der bei Push auf `main` das Companion-Repo `kvb-ha-map` benachrichtigt

### Fixes

- Haltestellen werden über Master-ID korrekt zusammengeführt, abgeschnittene Tafeln werden gemeldet
- Zeitdifferenzen in `analyze.sql` exakt statt über `julianday` berechnet

### Performance

- Kaltstart der Live-Karte beschleunigt

### Changed

- Umstellung des Paketmanagements auf `uv`
- Web-UI in das Package `kvb_hafas.webui` verschoben
- README überarbeitet (TOC, Badges, Contributing/License, vereinfachte Struktur)

