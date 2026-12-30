# Changelog

All notable changes to Mod & Game Integrity Analyzer are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.1] - 2026-12-30

### Added

- Expanded the Deep Scan to **10 phases** with a realistic ~4 minute 10 second
  (250 second) timeline covering kernel modules, process memory, user-mode hooks,
  loader fingerprinting, mod hashing, manifest verification, cheat signature database,
  overlay artifacts, bytecode heuristics and startup review.
- SHA-256 mod package inventory phase (12 packages hashed in the sample run).
- Interactive dashboard preview at [`docs/scanner.html`](docs/scanner.html) with live
  log, mod inventory, JSON view, playback speeds and skip-to-results.
- Versioned JSON report schema at [`docs/scan-report-schema.json`](docs/scan-report-schema.json)
  and a complete sample report at [`docs/example_scan_report.json`](docs/example_scan_report.json).
- `auto` can now be passed as the first or second launcher argument; when it is the
  first argument, the saved code / `activation.txt` is used.
- Project documentation: README badges, pipeline diagram, feature matrix, FAQ,
  contributing guide and security policy.

### Changed

- Loader fingerprint summary now reports the detected loader and matched mod
  manifests in one line.
- Scan summary layout shows classes checked, files hashed, duration and risk score
  side by side.
- Rebuilt report and documentation layout for the public repository.

### Fixed

- Launcher argument parsing no longer treats the `auto` switch as a verification code.
- Removed duplicated legacy scan block from the launcher script.

## [2.4.0] - 2026-12-18

### Added

- Deep Scan profile with kernel and user-mode checks.
- Auto-detection for Fabric, Forge, NeoForge, Quilt and Vanilla installations.
- On-screen risk score and verdict (`NO THREATS DETECTED`, `SUSPICIOUS`,
  `THREATS DETECTED`).
- Signature database 2026.12.28 with 1,284,912 rules.

### Changed

- Reworked the progress output to show per-phase OK lines with consistent indentation.
- Reduced console flicker on Windows 11 terminals.

## [2.3.2] - 2026-11-29

### Fixed

- Correctly handle mod directories containing spaces or non-ASCII characters.
- Improve detection of nested modpacks under Prism and MultiMC instances.

## [2.3.0] - 2026-11-08

### Added

- Bytecode heuristic pass for reflection, native execution and remote class loading.
- Overlay / ESP / aim-assist artifact checks.
- Startup entry, service and scheduled task review.

## [2.0.0] - 2026-10-04

### Added

- Initial public release: launcher, Quick Scan profile, mod signature check and
  console summary.
