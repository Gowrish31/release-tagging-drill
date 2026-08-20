# Standard Release Versioning Policy (`VERSIONING.md`)

## Executive Overview
To eliminate release chaos and ensure predictable, auditable deployments, all engineering teams working on the Checkout service must follow the versioning standards defined in this policy. Adherence to Semantic Versioning 2.0.0 (`semver.org`) and Git annotated tag conventions is strictly enforced for all production releases.

---

## 1. Semantic Versioning Rules (`MAJOR.MINOR.PATCH`)

Releases are formatted as `vMAJOR.MINOR.PATCH`, where each position explicitly communicates the nature and risk level of code changes:

| Position | Change Type | Incremented When... | Lower Positions Rule | Concrete Bump Example |
| :--- | :--- | :--- | :--- | :--- |
| **MAJOR** | Breaking Change | Incompatible API changes, schema breaking modifications, or removed endpoints. | Resets `MINOR` and `PATCH` to `0`. | `v1.4.2` → `v2.0.0` |
| **MINOR** | Feature Addition | New functionality added in a backward-compatible manner. | Resets `PATCH` to `0`. | `v1.4.2` → `v1.5.0` |
| **PATCH** | Bug Fix | Backward-compatible bug fixes, security patches, or performance optimizations. | `MAJOR` and `MINOR` remain unchanged. | `v1.4.2` → `v1.4.3` |

### Key Rule: Resetting Lower Positions
Whenever a higher version position is incremented, all lower positions **MUST** be reset to zero:
- Bumping `MINOR` from `v1.4.2` results in `v1.5.0` (NOT `v1.5.2`).
- Bumping `MAJOR` from `v1.4.2` results in `v2.0.0` (NOT `v2.4.2`).

---

## 2. Tag Naming Format

All release tags **MUST** strictly adhere to the following naming pattern:

```text
vMAJOR.MINOR.PATCH
```

### Formatting Rules:
1. **Lowercase `v` Prefix**: Every tag must start with a lowercase `v` (e.g., `v1.5.0`). Mixing prefixed (`v1.5.0`) and non-prefixed (`1.5.0`) tags is strictly prohibited as it breaks automated sorting routines.
2. **Three Standard Numeric Segments**: Exactly three integer numbers separated by dots representing `MAJOR`, `MINOR`, and `PATCH`.
3. **No Subjective Suffixes**: Suffixes such as `-final`, `-FINAL`, `-latest`, or `-prod` are strictly forbidden for stable releases.

### Standard Example:
- **`v1.5.0`** (Valid production release tag)

---

## 3. Annotated vs. Lightweight Tags Policy

### Mandatory Tag Type for Releases: **Annotated Tags**

All production and staging releases **MUST** be created as **Annotated Git Tags** (`git tag -a`).

```bash
git tag -a v1.5.0 -m "Release 1.5.0: add payment token caching and audit logging"
```

### Why Annotated Tags are Required:
- **Audit Metadata**: Annotated tags are full objects in the Git database. They store the tagger's name, email, timestamp, and a dedicated release annotation message.
- **Traceability**: Unlike lightweight tags (which are simple pointers to a commit hash), annotated tags record *who* cut the release, *when* it was cut, and *why*.
- **Cryptographic Security**: Annotated tags support GPG signing (`git tag -s`), enabling release verification before deployment.

### Lightweight Tag Policy:
Lightweight tags (`git tag v1.5.0`) are bare commit pointers with no metadata. They are **strictly forbidden** for production releases and may only be used for transient local development bookmarks.

---

## 4. Pre-Release Tagging Rules

Before a release is finalized, release candidates and pre-release builds must follow a standardized suffix pattern.

### Pre-Release Format:
```text
vMAJOR.MINOR.PATCH-<stage>.<number>
```
Where `<stage>` is `rc` (release candidate), `beta`, or `alpha`.

### Concrete Examples:
- `v1.5.0-rc.1` (First release candidate for version 1.5.0)
- `v1.5.0-rc.2` (Second release candidate for version 1.5.0)

### Ordering & Precedence:
According to SemVer 2.0.0, pre-release tags have a lower precedence than the associated normal version:

```text
v1.5.0-rc.1  <  v1.5.0-rc.2  <  v1.5.0
```

Git's version sorting command (`git tag --sort=-v:refname`) natively understands this precedence, ensuring that pre-releases correctly sort *before* the stable release `v1.5.0`.
