# Rollback Traceability & Incident Recovery (`TRACEABILITY.md`)

## Executive Summary
This document demonstrates how a clean, semantic tag history enables deterministic, one-command rollbacks during production outages. By replacing ambiguous tags (`latest-good`, `v2-final-FINAL`, `release_2`) with annotated `vMAJOR.MINOR.PATCH` tags, incident responders can instantly query tag history, identify the last known-good release, and execute a precise rollback without ambiguity or guesswork.

---

## 1. Rollback Execution Workflow

When a production incident occurs on the active release (`v2.0.0`), the incident responder executes the following two-step rollback workflow:

### Step 1: Query the Sortable Release History
Run Git's version-sort command to list all releases in reverse chronological order:

```bash
git tag --sort=-v:refname
```

**Expected Command Output:**
```text
v2.0.0
v1.2.0
v1.1.1
v1.1.0
v1.0.0
```

### Step 2: Checkout the Target Known-Good Tag
Inspect the tag list to identify the release immediately preceding `v2.0.0` (`v1.2.0`), then check out that exact tagged version:

```bash
git checkout v1.2.0
```

*Note: In automated deployment pipelines, the deployment script targets the tagged ref directly (e.g., `helm upgrade --set image.tag=v1.2.0` or `kubectl set image deployment/checkout checkout=checkout:v1.2.0`).*

---

## 2. Step-by-Step Incident Simulation

### Scenario: Production Regression in `v2.0.0`
1. **09:00 AM**: Operations deploys `v2.0.0` (`82535d9`).
2. **09:05 AM**: High error rate detected (e.g., payment checkout failure).
3. **09:06 AM (Diagnosis)**: Responder runs `git tag --sort=-v:refname` to view release order.
4. **09:07 AM (Action)**: Responder executes `git checkout v1.2.0` and redeploys `v1.2.0` (`c17d4c4`).
5. **09:08 AM (Resolution)**: Production service restored to stable baseline within 2 minutes.

---

## 3. Comparative Traceability Analysis

### Why New Tags Guarantee Precision vs. Legacy Guesswork

> **Traceability Justification**:
> Our standardized, annotated Semantic Versioning history converts release rollbacks from a risky archaeology project into a deterministic, single-command action. Under the legacy system, responders faced ambiguous names like `latest-good` or `release_2` that mapped to wrong or unannotated commits, directly causing secondary outages like `502 Bad Gateway` errors. With annotated `vMAJOR.MINOR.PATCH` tags sorted via `git tag --sort=-v:refname`, incident responders can programmatically identify the exact previous commit, inspect its release metadata (`git show v1.2.0`), and execute a 100% reproducible rollback in seconds.
