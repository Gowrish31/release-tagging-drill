# Release to Deployment Map (`RELEASE-MAP.md`)

## Executive Summary
This release map provides an authoritative, auditable mapping between semantic version tags, Git commit hashes, release dates, target environments, and shipped features. It serves as the single source of truth for Operations and Engineering to answer two critical incident questions: **"What version is currently running in production?"** and **"What exact tag do we roll back to?"**

---

## Tag to Commit & Deployment Mapping Table

| Version (Tag) | Commit (Short Hash) | Date | Environment / Status | What Shipped |
| :--- | :--- | :--- | :--- | :--- |
| **`v2.0.0`** | `82535d9` | 2026-06-06 | Production (Active) | Major checkout service architectural upgrade, enhanced application runner, and service config payload. |
| **`v1.2.0`** | `c17d4c4` | 2026-06-06 | Staging / Rollback Target | Initial core `src/app.js` service initialization and execution loop implementation. |
| **`v1.1.1`** | `86989b6` | 2026-06-06 | Deprecated | Documentation patch: updated old release notes (`docs/release-notes-old.md`) and historical `CHANGELOG.md`. |
| **`v1.1.0`** | `28bd110` | 2026-06-06 | Archived | Incident logging framework (`docs/incident-log.md`) and deployment history tracker (`docs/deployment-history.md`). |
| **`v1.0.0`** | `4febcc6` | 2026-06-06 | Baseline | Repository initialization, baseline structure, and initial repository scaffolding. |

---

## Historical Mapping Matrix (Legacy Repair Mapping)

To reconcile pre-existing un-annotated tags documented in operational records (`docs/deployment-history.md` & `docs/incident-log.md`), the table below maps legacy unversioned labels to their standardized SemVer equivalents:

| Legacy Tag / Label | Replaced By | Associated Commit | Reconciled Status |
| :--- | :--- | :--- | :--- |
| `version-1.0` | `v1.0.0` | `4febcc6` | Normalized to standard SemVer with `v` prefix. |
| `release_2` | `v1.1.0` | `28bd110` | Mapped unannotated release label to traceable tag. |
| `1.5.0` | `v1.1.1` | `86989b6` | Standardized unprefixed number to clean SemVer tag. |
| `latest-good` | `v1.2.0` | `c17d4c4` | Replaced floating label with fixed annotated release tag. |
| `v2-final-FINAL` | `v2.0.0` | `82535d9` | Replaced informal suffix with formal `v2.0.0` MAJOR bump tag. |

---

## Traceable Rollback Demonstration

In the event of a production incident running `v2.0.0`, the operations team executes the following precise rollback commands:

```bash
# 1. Query the sortable release history
git tag --sort=-v:refname
# Output:
# v2.0.0
# v1.2.0
# v1.1.1
# v1.1.0
# v1.0.0

# 2. Roll back to the last known-good release tag, then redeploy
git checkout v1.2.0
```

### Traceability Justification
Our standardized, annotated Semantic Versioning history converts release rollbacks from a risky archaeology project into a deterministic, single-command action. Under the legacy system, responders faced ambiguous names like `latest-good` or `release_2` that mapped to wrong or unannotated commits, directly causing secondary outages like `502 Bad Gateway` errors. With annotated `vMAJOR.MINOR.PATCH` tags sorted via `git tag --sort=-v:refname`, incident responders can programmatically identify the exact previous commit, inspect its release metadata (`git show v1.2.0`), and execute a 100% reproducible rollback in seconds.
