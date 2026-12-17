# Work Order: WO-014 — SPL Cinderleaf Offline HTML Export

> **Synthetic Illustration Notice:** All identities, commit hashes, artifact checksums, build runs, and test outputs in this example are 100% fictional. No actual software build, production system, or credential is represented.

## Identification & Responsibility

| Field | Value |
| :--- | :--- |
| **Work Order ID** | `WO-014` |
| **Date Opened** | `2026-12-15` |
| **Status** | `Blocked pending required verification` |
| **Primary Owner (Single)** | `Assistant-Build` |
| **Contributors / Tools** | `Local Node test runner, isolated CI build runner` |
| **Human Approver (Non-Author)** | `Maya Chen` |
| **Verification Environment** | `Isolated non-production Windows 11 x64 CI and test VM` |
| **Intended Deployment Environment** | `Windows 11 x64 — PRODUCTION (requires Human Release Sign-Off)` |
| **Baseline Version** | `v1.4.2` |
| **Proposed Version** | `v1.5.0` |
| **Working Branch** | `feat/html-export` |

**Baseline Commit (Full 40-char SHA):**
```text
9d12a40b6713e8fc42a915d680e37b24c105fa86
```

## Objective
Allow SPL Cinderleaf users to export notebooks to standalone offline HTML files while preserving all existing notebooks and custom user preferences during upgrades from `v1.4.2`.

## Scope Boundaries
- **Included:**
  - Offline HTML export (`src/export/html_exporter.ts`) with inline CSS, script sanitization, and embedded local images.
  - "Export as HTML..." File menu action (`src/ui/file_menu.ts`).
  - Export preference migration (`src/storage/settings_migration.ts`) writing `settings.json.v142.bak` before adding `export.defaultTheme`.
  - Automated unit and regression tests for rendering, script sanitization, and local image paths.
- **Excluded (Do Not Touch):**
  - Cloud synchronization or any outbound network functionality.
  - Automatic updater service and code-signing infrastructure.
  - Production deployment, published `v1.4.2` release tag, and release publishing.

## Acceptance Criteria & Required Evidence
Every required check must end with one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`. If a replacement installer is built (`SPLC-150-C02`), applicable rollback and recovery verification results are also recorded here alongside the replacement candidate's check results.

| ID | Required Check | Verification Environment | Required Evidence | Author Result | Fictional Evidence Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Windows x64 installer builds cleanly | Isolated Windows x64 CI (Non-Prod) | Build ID, log reference, exact filename + 64-char SHA-256 | `PASS` | Build 482, artifact manifest `C01` |
| T-02 | Existing 42 unit tests + 6 new exporter/sanitizer tests pass | Isolated CI (Non-Prod) | Test command output showing 48/48 passing (0 skipped/failed) | `PASS` | Build 482, unit test log `48/48 passed` |
| T-03 | Offline HTML export renders cleanly with network disabled | Isolated Test Machine (Non-Prod) | Smoke note covering 5 synthetic notes, embedded images, and zero external requests | `PASS` | Smoke note `C01` (5 notes + embedded images) |
| T-04 | Windows 11 clean upgrade from `v1.4.2` to `v1.5.0-rc1` preserving 10 synthetic notes and recorded custom preferences | Isolated Windows 11 x64 Test VM (Non-Prod) | **Pre-upgrade custom settings snapshot** (`theme`, `editor.fontSize`, `autosaveIntervalSec`, `defaultNotebookDir`), **explicit post-migration settings comparison** proving every custom value was preserved alongside `export.defaultTheme` (backup creation alone is insufficient), verified `settings.json.v142.bak`, all 10 notes intact, and offline HTML export pass | `NOT RUN` | Interactive Windows 11 test VM unavailable in authoring environment |

## Stop Conditions
Stop work immediately and escalate to Maya Chen instead of improvising if:
- Any edit touches production systems, published release tags, or excluded modules.
- Any real user data, secret, token, or signing credential appears in diffs, fixtures, or logs.
- Any unexpected network call is required for HTML export.
- Any existing test fails or requires weakening to pass.
- Any required verification environment is unavailable (record `NOT RUN` honestly; never fabricate or waive it).

## Work Approval (Authorizes Implementation Only)
> **Separation Notice:** Approving this work order authorizes implementation and non-production verification within the approved scope below. It is separate from `Assistant-Build`'s handoff signature below and does **not** authorize merging to `main`, tagging, or releasing `v1.5.0` to production (which require a separate Human Release Sign-Off in `03-human-release-signoff.md`).

- **Approved By (Human Approver):** `Maya Chen`
- **Work Approval Date:** `2026-12-15`
- **Approved Scope:** `WO-014` Objective, Included items (`src/export/html_exporter.ts`, `src/ui/file_menu.ts`, `src/storage/settings_migration.ts`, and unit/regression tests), Excluded boundaries, Acceptance Criteria `T-01`–`T-04`, and Stop Conditions on working branch `feat/html-export` in the non-production Verification Environment only.

`Work Approved: Maya Chen | 2026-12-15`

## Exact Candidate Identity

| Field | Value |
| :--- | :--- |
| **Candidate ID** | `SPLC-150-C01` |
| **Build ID & Evidence Ref** | `Build 482 — Artifact Manifest C01 (2026-12-15T14:18:00Z)` |
| **Verification Environment** | `Isolated non-production Windows 11 x64 CI and test VM` |
| **Intended Deployment Environment** | `Windows 11 x64 — PRODUCTION` |

**Candidate Commit (Full 40-char SHA):**
```text
c84e2b1f09a763d548e210bcf671a325d9840e76
```

**Exact Artifact Filename:**
```text
SPL-Cinderleaf-1.5.0-rc1-win-x64.exe
```

**Complete Artifact SHA-256 (64-char):**
```text
7b4e921da602fc3851b790e4c6a82d135f09bc74e2186a93d5074ec86fb091a2
```

## Author Handoff
- **Summary of Changes:**
  - Implemented offline HTML exporter with inline stylesheet, strict `<script>` / `<iframe>` / `on*` attribute sanitization, and normalized local image embedding.
  - Added "Export as HTML..." to the File menu.
  - Added settings migration that writes `settings.json.v142.bak` before adding `export.defaultTheme`.
  - Added 6 unit tests covering HTML sanitization, missing image fallback, and Windows/POSIX path separators.
- **Gaps, Missing Checks & Risks:** `T-04` (`NOT RUN`) — Windows 11 upgrade migration has not been executed end-to-end; pre-install vs. post-migration custom settings preservation and notebook access remain unverified on the compiled Windows installer.
- **Boundary Confirmation:** Confirmed zero production systems, published release tags, or real user data were accessed.

`Signed: Assistant-Build | 2026-12-15`
