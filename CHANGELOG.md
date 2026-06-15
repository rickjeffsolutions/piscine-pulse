# CHANGELOG

All notable changes to PiscinePulse are documented here.
Format loosely follows keepachangelog.com but honestly I've been inconsistent since v0.4, sorry.

---

## [1.7.2] - 2026-06-15

### Fixed
- pH sensor drift compensation was applying the correction factor *before* temp normalization instead of after. Was like this since March apparently. Nadège noticed it on the Marseille cluster and I kept ignoring the ticket (PP-1183) because I thought it was her config. It was not her config. Sorry Nadège.
- Chlorine ppm readings above 4.2 were getting silently clamped to 4.2 due to an off-by-one in `clamp_sensor_output()`. Nobody noticed because who runs their pool at 4.2+ ppm? Apparently three clients in Lyon.
- Fix crash in underwriter dashboard when policy_start_date is null — this was introduced in 1.7.0 and I have no idea how it passed staging, the test pool has no null dates, obviously
- Turbidity alerts were firing twice on reconnect due to event listener not being cleaned up properly. Classic. PP-1201.
- Fixed the "last calibration" timestamp showing epoch 0 (Jan 1 1970) for sensors that had never been manually calibrated. Now shows `N/A`. Much less alarming.

### Changed
- Underwriter dashboard: risk score breakdown now shows sub-scores by sensor category instead of one opaque number. Took way longer than it should have because the scoring model was written by someone (me, in 2024) who apparently hated future-me
- Sensor calibration interval default changed from 72h to 48h per the updated EN 16713-3 guidance. Had to add a migration for existing installations — see `migrations/1.7.2_calibration_interval.sql`
- Turbidity threshold for "alert" tier bumped from 1.5 NTU to 1.8 NTU after feedback from underwriters at Helvetia. Their actuaries apparently ran the numbers and 1.5 was generating too many false-risk flags on outdoor pools in summer. Fine.
- Renamed internal function `calculate_risk_v2()` to `calculate_risk()` — the old `calculate_risk()` has been dead code since v1.3, TODO ask Riku if we can fully delete the old file or if there's some compliance reason it's still there <!-- PP-1198, open since April 14 -->

### Added
- New calibration drift report in admin panel — shows per-sensor deviation over last 30 days as a sparkline. Looks nice actually, proud of this one
- Underwriter dashboard: export to PDF now includes sensor calibration status per pool. Feature request from Generali team, took forever because of the `wkhtmltopdf` unicode issues (see commit b3f9a12)
- Added `SENSOR_CALIBRATION_STRICT_MODE` env flag — when true, any sensor that hasn't been calibrated within the configured interval will be marked as "data unverified" in the underwriter view. Off by default, Riku's idea, good idea.

### Notes
<!-- this release was supposed to go out Friday but the pdf export thing ate my whole weekend -->
<!-- lasciate ogni speranza voi che toccate il modulo di esportazione -->

---

## [1.7.1] - 2026-05-02

### Fixed
- Regression from 1.7.0: pool status websocket was disconnecting after exactly 60s due to nginx keepalive misconfiguration in the bundled docker-compose. PP-1167.
- ORP sensor readings were being stored with wrong units (mV vs V) in one specific code path. Only affected sensors added via the bulk import CSV flow. PP-1171.
- Minor: underwriter dashboard "pools at risk" counter was including archived pools. Obviously wrong.

### Changed
- Upgraded `asyncpg` to 0.29.0 after the connection pool exhaustion issues we had in April

---

## [1.7.0] - 2026-04-18

### Added
- Underwriter dashboard v1 — finally shipped after approximately forever
- Multi-pool comparison view
- Sensor health scoring (the v1 version, the v2 rewrite is in 1.7.2)
- Support for Hanna Instruments BL121 pH probes (PP-1099)

### Fixed
- Various things I didn't write down at the time, regrets

### Known Issues
- PDF export broken for non-ASCII pool names (fixed in 1.7.2)
- Risk score is opaque single number (improved in 1.7.2)

---

## [1.6.x] - 2026-01-09 through 2026-03-28

See `CHANGELOG_archive_pre170.md` for older entries. I split the file because it was getting unwieldy. The archive goes back to v0.3.

---

<!-- dernière mise à jour: 2026-06-15 02:47 — bon courage à celui qui reprend ça -->