# Official Release Notes (`RELEASES.md`)

## Overview
This document contains the official changelog and release notes for the Checkout service. Each entry documents the changes introduced in that version, categorized by change type (Added, Changed, Fixed), and explicitly identifies the **Rollback Target** (the previous known-good release) to enable safe recovery during production incidents.

---

## [v2.0.0] - 2026-06-06

### Summary
Major architectural release for the Checkout service runner introducing upgraded service execution logic and updated placeholder configurations.

### Added
- Implemented dummy checkout service runner loop in `src/app.js`.
- Added runtime logging for `SERVICE_NAME` and `SERVICE_VERSION`.

### Changed
- Refactored core checkout execution flow to support modular service startup.

### Rollback Target
- **Rollback Version**: `v1.2.0` (Commit: `c17d4c4`)
- **Rollback Rationale**: `v1.2.0` is the last known-good MINOR release before the `v2.0.0` MAJOR architecture bump.

---

## [v1.2.0] - 2026-06-06

### Summary
Feature release introducing the foundational application code structure for the Checkout service.

### Added
- Created `src/app.js` containing initial application logic.
- Created `src/README.md` with service initialization guidelines.

### Fixed
- Replaced ambiguous operational pointer tags (`latest-good`) with an auditable annotated release tag.

### Rollback Target
- **Rollback Version**: `v1.1.1` (Commit: `86989b6`)
- **Rollback Rationale**: `v1.1.1` provides a stable documentation and configuration baseline prior to the initial application code rollout.

---

## [v1.1.1] - 2026-06-06

### Summary
Patch release resolving legacy release note inconsistencies and establishing a structured changelog.

### Added
- Standardized historical changelog entries in `CHANGELOG.md`.

### Fixed
- Corrected conflicting release notes in `docs/release-notes-old.md`.
- Normalized legacy tag formats (`1.5.0` → `v1.1.1`).

### Rollback Target
- **Rollback Version**: `v1.1.0` (Commit: `28bd110`)
- **Rollback Rationale**: `v1.1.0` contains the verified telemetry and incident logging baseline.

---

## [v1.1.0] - 2026-06-06

### Summary
Minor release introducing operational incident tracking and deployment history documentation.

### Added
- Added `docs/incident-log.md` detailing root cause analysis for past tagging failures.
- Added `docs/deployment-history.md` for auditing past production promotions.

### Changed
- Replaced unannotated tag `release_2` with annotated SemVer tag `v1.1.0`.

### Rollback Target
- **Rollback Version**: `v1.0.0` (Commit: `4febcc6`)
- **Rollback Rationale**: `v1.0.0` is the initial repository baseline commit.

---

## [v1.0.0] - 2026-06-06

### Summary
Initial major baseline release establishing the Checkout service repository scaffolding.

### Added
- Initialized Git repository structure.
- Created base `README.md` file.

### Rollback Target
- **Rollback Version**: *None (Initial Release)*
- **Rollback Rationale**: N/A — this is the foundational commit of the repository.
