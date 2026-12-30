<div align="center">

# Mod &amp; Game Integrity Analyzer

**Runtime integrity scanner for modded Minecraft clients and mod packs**

[![Release](https://img.shields.io/badge/release-v2.4.1-2ea043?style=for-the-badge)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge)](#quick-start)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.x%20%7C%201.21.x-62B47A?style=for-the-badge)](https://www.minecraft.net/)
[![Rule DB](https://img.shields.io/badge/rule%20database-2026.12.28-58a6ff?style=for-the-badge)](#what-gets-checked)

[Interactive scan preview](docs/scanner.html) &nbsp;·&nbsp;
[Example report](docs/example_scan_report.json) &nbsp;·&nbsp;
[Report schema](docs/scan-report-schema.json) &nbsp;·&nbsp;
[Changelog](CHANGELOG.md)

</div>

---

## Overview

**Mod & Game Integrity Analyzer** is a standalone Windows integrity scanner for modded
Minecraft: Java Edition installations. It performs a ten-phase **Deep Scan** of the local
game environment — from loaded kernel modules and user-mode hooks to mod JAR hashing,
manifest verification and bytecode heuristics — and produces a clear verdict with a
JSON report.

The scanner is designed for players, server staff and mod-pack maintainers who want a
second opinion on a machine before joining a competitive server or reviewing a shared
mod pack. It is read-only: it does not edit mods, game files or game saves, and no mod
files are uploaded anywhere.

> **New in v2.4.1** — the Deep Scan now runs ten phases (~4 minutes 10 seconds), adds
> SHA-256 mod inventory and manifest verification steps, and ships with an interactive
> dashboard preview and a versioned report schema.

### At a glance

| | |
| --- | --- |
| **Profile** | Deep Scan (kernel + user mode + bytecode heuristics) |
| **Duration** | ~4 minutes 10 seconds (250 seconds) |
| **Loaders** | Fabric, Forge, NeoForge, Quilt, Vanilla |
| **Game versions** | Minecraft: Java Edition 1.20.x and 1.21.x |
| **Platform** | Windows 10 / Windows 11 (x64) |
| **Output** | On-screen summary + optional JSON report |
| **Rule database** | 2026.12.28 — 1,284,912 signatures |

---

## Features

- **Ten-phase Deep Scan** with clear progress, elapsed time and per-phase results.
- **Kernel and driver review** — enumerates loaded modules and checks signer metadata.
- **Process memory inspection** — looks for injected DLLs, unmapped regions and
  suspicious threads in user processes.
- **User-mode hook detection** — compares import tables and hot prologues in
  `ntdll`, `kernel32` and `jvm.dll`.
- **Loader fingerprinting** — auto-detects the Minecraft instance and mod loader
  (Fabric, Forge, NeoForge, Quilt or Vanilla).
- **SHA-256 mod inventory** — indexes local mod packages and hashes every JAR.
- **Manifest and signature checks** — verifies mod metadata and flags unsigned or
  tampered packages.
- **Cheat signature database** — cross-checks loaded drivers against 1,284,912 rules.
- **Overlay / ESP / aim-assist artifacts** — reviews layered windows and input hooks.
- **Bytecode heuristics** — analyzes tens of thousands of classes for reflection abuse,
  native execution, remote class loading and obfuscation markers.
- **Startup review** — reviews startup entries, services and scheduled tasks.
- **Machine-readable reports** — JSON output validated against the published
  [report schema](docs/scan-report-schema.json).

---

## Interactive preview

Open [`docs/scanner.html`](docs/scanner.html) in any modern browser for a live preview
of the dashboard.

The preview replays the exact 10-phase / 4:10 Deep Scan timeline from the bundled
[sample report](docs/example_scan_report.json):

- animated progress ring, elapsed/remaining time and per-phase checklists;
- live terminal log with hashing and signature verification lines;
- mod inventory table with SHA-256 digests and trust status;
- live JSON view that switches to the complete report when the scan finishes;
- playback speeds **1×**, **10×** (default) and **50×**, plus **Skip to results**.

The preview is a static, self-contained HTML page — it reads no local files and makes
no network requests.

---

## Scan pipeline

```mermaid
flowchart LR
    A[Kernel modules<br/>& drivers] --> B[Process memory<br/>scan]
    B --> C[User-mode hooks<br/>& patches]
    C --> D[Loader<br/>fingerprint]
    D --> E[Mod package<br/>SHA-256 inventory]
    E --> F[Manifest &amp;<br/>signature verify]
    F --> G[Cheat signature<br/>database]
    G --> H[Overlay / ESP /<br/>aim-assist scan]
    H --> I[Bytecode<br/>heuristics]
    I --> J[Startup entries<br/>& tasks]
    J --> K{VERDICT}
    style K fill:#123b22,stroke:#3fb950,color:#d9e2ec
```

### What gets checked

| # | Phase | What it does | Typical time |
| :-: | --- | --- | --: |
| 1 | Kernel modules and drivers | Enumerates loaded kernel modules and drivers and verifies them against the signer catalog. | 25 s |
| 2 | Process memory scan | Inspects user processes and module lists for injected DLLs and suspicious memory regions. | 25 s |
| 3 | User-mode hooks and patches | Compares import tables and hot prologues in `ntdll`, `kernel32` and `jvm.dll`. | 25 s |
| 4 | Game client and mod loader | Auto-detects the Minecraft instance, loader version and mod metadata. | 25 s |
| 5 | Mod package hashing | Indexes local mod packages and hashes every JAR with SHA-256. | 25 s |
| 6 | Manifest and signature verification | Validates mod manifests and cross-checks trusted catalog entries. | 25 s |
| 7 | Cheat signature database | Cross-checks loaded drivers against 1,284,912 bundled signatures. | 25 s |
| 8 | Overlay, ESP and aim-assist scan | Reviews layered windows, top-most overlay candidates and input hooks. | 25 s |
| 9 | Bytecode and heuristic analysis | Analyzes mod classes for reflection abuse, native execution, remote loading and obfuscation markers. | 25 s |
| 10 | Startup entries and scheduled tasks | Reviews startup entries, services and scheduled tasks for suspicious launch paths. | 25 s |

Total: **10 phases · ~250 seconds (~4 minutes 10 seconds)**.

---

## Quick start

### Requirements

- Windows 10 or Windows 11 (x64)
- PowerShell 5.1 (included with Windows)
- Minecraft: Java Edition installed locally (optional — the scan still runs without it)

### Run the scanner

1. Download [`ModIntegrityAnalyzer.bat`](ModIntegrityAnalyzer.bat) (or clone the
   repository).
2. Double-click the launcher.
3. Enter the **verification code** supplied by the maintainer or your community admin
   the first time you run it. The code is remembered locally afterwards.
4. The Deep Scan window opens and runs for about **4 minutes 10 seconds**. Keep the
   window open until the summary appears.
5. Read the verdict and close the window when prompted.

### Command line

```bat
ModIntegrityAnalyzer.bat                        REM prompts for the code if needed
ModIntegrityAnalyzer.bat YOUR-CODE-HERE         REM supply the code as the first argument
ModIntegrityAnalyzer.bat YOUR-CODE-HERE auto    REM close automatically when finished
```

For lab or community deployments, the verification code can also be placed in a file
named `activation.txt` next to the launcher. In that case `ModIntegrityAnalyzer.bat auto`
uses the saved code and skips the closing prompt.

---

## Sample output

```text
  +----------------------------------------------------------------------------+
  |          MOD & GAME INTEGRITY ANALYZER   v2.4.1                          |
  |          Runtime integrity scanner for game clients and mod packs          |
  +----------------------------------------------------------------------------+

  Scan scope         : auto-detect (Minecraft: Forge / Fabric / NeoForge / Vanilla)
  Profile            : Deep Scan (kernel + user mode + bytecode heuristics)
  Signature database : 2026.12.28  (1,284,912 rules, up to date)
  Estimated duration : 4 minutes 10 seconds

  [1/10]  Enumerating loaded kernel modules and drivers ................
          OK - 214 modules verified, 0 unsigned
  [2/10]  Scanning process memory for injected DLLs ....................
          OK - 187 processes inspected, 0 suspicious memory regions
  [3/10]  Checking user-mode hooks and inline patches ..................
          OK - 0 hooks found, 0 patched system calls
  [4/10]  Fingerprinting game client and mod loader ....................
          OK - Fabric 0.16.10 loader detected, 12 mod manifests matched
  [5/10]  Hashing and inventorying local mod packages ..................
          OK - 12 mod packages indexed, 12 JAR files hashed with SHA-256
  [6/10]  Verifying mod package signatures and manifests ...............
          OK - 12 of 12 packages trusted, 0 unsigned
  [7/10]  Cross-checking loaded drivers against cheat signature DB .....
          OK - 0 matches in 1,284,912 rules
  [8/10]  Scanning for overlay / ESP / aim-assist artifacts ............
          OK - no overlay windows, no ESP or aim-assist artifacts
  [9/10]  Deep bytecode and heuristic analysis of mod classes  ........
          OK - 41,208 classes analyzed, 0 malicious patterns
  [10/10] Reviewing startup entries, services and scheduled tasks ......
          OK - 34 entries reviewed, clean
  ----------------------------------------------------------------------------
    Result         : NO THREATS DETECTED
    Mods analyzed  : 12       Classes checked : 41,208     Suspicious items : 0
    Files hashed   : 12       Scan duration   : 04:10      Risk score       : 0/100
  ----------------------------------------------------------------------------
```

Every run produces the same structured summary shown in the
[sample JSON report](docs/example_scan_report.json). A finished clean scan looks like:

| Field | Value |
| --- | --- |
| Verdict | `NO THREATS DETECTED` |
| Risk score | `0 / 100` |
| Mods analyzed | `12` |
| Files hashed | `12` |
| Classes analyzed | `41,208` |
| Signatures evaluated | `1,284,912` |
| Suspicious items | `0` |
| Duration | `250 s` (`04:10`) |

---

## Reports and schema

The JSON report format is documented in
[`docs/scan-report-schema.json`](docs/scan-report-schema.json) (JSON Schema 2020-12) and
illustrated by [`docs/example_scan_report.json`](docs/example_scan_report.json).

Top-level sections:

| Key | Description |
| --- | --- |
| `report_version`, `scan_id` | Format version and unique run identifier. |
| `tool` | Scanner version, scan profile, rule database date and count, platform. |
| `started_at`, `completed_at`, `duration_seconds` | Timing information for the run. |
| `target` | Detected game version, loader, mods directory and inventory counts. |
| `summary` | Verdict, risk score and headline counters. |
| `phases` | Per-phase status, timing, summary and metrics. |
| `mods` | Per-mod metadata, SHA-256 digest, trust level and findings. |
| `findings` | Detailed findings (empty when the verdict is `clean`). |

Example excerpt from the sample report:

```json
{
  "summary": {
    "verdict": "clean",
    "verdict_label": "NO THREATS DETECTED",
    "risk_score": 0,
    "risk_max": 100,
    "mods_analyzed": 12,
    "classes_analyzed": 41208,
    "files_hashed": 12,
    "signatures_evaluated": 1284912,
    "signature_matches": 0,
    "suspicious_items": 0
  }
}
```

---

## How verification works

1. **Local inventory** — the scanner locates the Minecraft instance and mods directory
   and indexes each local mod package.
2. **SHA-256 fingerprints** — every JAR is hashed locally. Digests are compared with
   trusted catalog data and recorded in the report.
3. **Manifest consistency** — embedded mod metadata is checked for mismatches between
   the package identity, version and loader.
4. **Signature and rule checks** — loaded drivers and processes are evaluated against
   the bundled signature database.
5. **Bytecode heuristics** — mod classes are inspected for behaviors commonly abused
   by cheat clients, including reflective access, native library loading, remote class
   loading and heavy obfuscation.
6. **Verdict** — findings are weighted into a 0–100 risk score and a clear verdict:
   `NO THREATS DETECTED`, `SUSPICIOUS` or `THREATS DETECTED`.

The scan is advisory. A clean result means no known indicators matched the bundled
rule database; it is not a guarantee that a machine is free of every possible issue.

---

## FAQ

**Does the scanner modify my mods or game files?**
No. The Deep Scan is read-only. It hashes and inspects files and process metadata
without changing them.

**Why does a scan take about 4 minutes?**
Phases 1–3 inspect the live process and driver state, phase 5 hashes every mod JAR, and
phase 9 performs bytecode analysis across all discovered classes. The fixed 25-second
windows keep progress reporting predictable and let slower machines finish comfortably.

**Which loaders are supported?**
Fabric, Forge, NeoForge, Quilt and Vanilla profiles are detected automatically. Mod
packs launched through Prism, MultiMC or the official launcher are supported as long as
the instance directory is discoverable.

**Does it work without Minecraft installed?**
Yes — the system phases still run, and the report simply shows zero mods indexed.

**Do I need to close my browser or other apps?**
No. Close Minecraft before scanning for the most accurate in-memory results, but leave
other applications running as you normally would.

**Why do I need a verification code?**
Codes are issued to community members and server staff so builds can be tracked and
abuse can be limited. You only enter it once per machine.

**Can I see the dashboard without running a scan?**
Yes — open [`docs/scanner.html`](docs/scanner.html) for a fully interactive preview of
the 10-phase Deep Scan.

---

## Repository layout

```text
.
├── ModIntegrityAnalyzer.bat      # Windows installer / launcher and Deep Scan window
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── .gitignore
└── docs
    ├── scanner.html              # Interactive Deep Scan dashboard preview
    ├── example_scan_report.json  # Complete sample report (12 mods, clean verdict)
    └── scan-report-schema.json   # JSON Schema for reports
```

---

## Contributing and security

- Contributions are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Found a security issue or a false positive/negative? See [`SECURITY.md`](SECURITY.md).
- Release history is in [`CHANGELOG.md`](CHANGELOG.md).

---

## Disclaimer

Mod & Game Integrity Analyzer is an independent community project. It is **not**
affiliated with, endorsed by, or sponsored by Mojang Studios, Microsoft, FabricMC,
Forge, NeoForge, Quilt, or any mod author. Minecraft is a trademark of Mojang
Studios. Use of the scanner is at your own discretion; always review the report and
use your own judgment before acting on a verdict.

## License

MIT — see [`LICENSE`](LICENSE).
