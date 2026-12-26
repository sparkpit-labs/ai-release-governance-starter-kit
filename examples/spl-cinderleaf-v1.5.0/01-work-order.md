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
| **Independent Reviewer (Non-Author)** | `Assistant-Review` |
| **Human Approver (Non-Author)** | `Maya Chen` |
| **Repository & Working Branch** | `example-org/spl-cinderleaf — feat/html-export` |
| **Verification Environment** | `Isolated non-production Windows 11 x64 CI and test VM` |
| **Intended Deployment Environment** | `Windows 11 x64 — PRODUCTION (requires Human Release Sign-Off)` |
| **Baseline Version** | `v1.4.2` |
| **Proposed Version** | `v1.5.0` |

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
  - Public branch pushes, PR submission, production deployment, published `v1.4.2` release tag, and release publishing.

## Acceptance Criteria & Required Evidence
Every required check must end with one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`. If a replacement installer is built (`SPLC-150-C02`), applicable rollback and recovery verification results are also recorded here alongside the replacement candidate's check results.

| ID | Required Check | Verification Environment | Required Evidence | Author Result | Fictional Evidence Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Windows x64 installer builds cleanly | Isolated Windows x64 CI (Non-Prod) | Build ID, log reference, exact filename + 64-char SHA-256 | `PASS` | Build 482, artifact manifest `C01` |
| T-02 | Existing 42 unit tests + 6 new exporter/sanitizer tests pass | Isolated CI (Non-Prod) | Test command output showing 48/48 passing (0 skipped/failed) | `PASS` | Build 482, unit test log `48/48 passed` |
| T-03 | Offline HTML export renders cleanly with network disabled | Isolated Test Machine (Non-Prod) | Smoke note covering 5 synthetic notes, embedded images, and zero external requests | `PASS` | Smoke note `C01` (5 notes + embedded images) |
| T-04 | Windows 11 clean upgrade from `v1.4.2` to `v1.5.0-rc1` preserving 10 synthetic notes and recorded custom preferences | Isolated Windows 11 x64 Test VM (Non-Prod) | **Pre-upgrade custom settings snapshot** (`theme`, `editor.fontSize`, `autosaveIntervalSec`, `defaultNotebookDir`), **explicit post-migration settings comparison** proving every custom value was preserved alongside `export.defaultTheme` (backup creation alone is insufficient), verified `settings.json.v142.bak`, all 10 notes intact, and offline HTML export pass | `NOT RUN` | Interactive Windows 11 test VM unavailable in authoring environment |
| RB-01 | Rollback recovery from upgraded `v1.5.0-rc1` test profile back to verified `v1.4.2` | Isolated Windows 11 x64 Test VM (Non-Prod) | Verified `SPL-Cinderleaf-1.4.2-win-x64.exe` 64-char SHA-256 (`5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39`), downgrade execution log, restored `settings.json.v142.bak`, clean launch, and all 10 synthetic notes + custom preferences intact | `NOT RUN` | Interactive Windows 11 test VM unavailable in authoring environment |

## Stop Conditions
Stop work immediately and escalate to Maya Chen instead of improvising if:
- Any edit touches production systems, public pushes, PR creation, published release tags, or excluded modules.
- Any real user data, secret, token, or signing credential appears in diffs, fixtures, or logs.
- Any unexpected network call is required for HTML export.
- Any existing test fails or requires weakening to pass.
- Any required verification environment is unavailable (record `NOT RUN` honestly; never fabricate or waive it).

## Work Approval (Authorizes Implementation Only)
> **Separation Notice:** Approving this work order authorizes implementation and non-production verification within the approved scope below. It is separate from `Assistant-Build`'s handoff signature below and does **not** authorize pushing a public branch, opening a PR, merging to `main`, tagging, or releasing `v1.5.0` to production (each requires its own explicit human authorization, culminating in `03-human-release-signoff.md`).

- **Approved By (Human Approver):** `Maya Chen`
- **Work Approval Date:** `2026-12-15`
- **Approved Scope:** `WO-014` Objective, Included items (`src/export/html_exporter.ts`, `src/ui/file_menu.ts`, `src/storage/settings_migration.ts`, and unit/regression tests), Excluded boundaries, Acceptance Criteria `T-01`–`T-04` and `RB-01`, and Stop Conditions on working branch `feat/html-export` in the non-production Verification Environment only.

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

## Author Handoff — Part A: Factual Status, Gaps & Boundary Confirmation
> **Blind First-Pass Review Rule:** All sections above and all of Part A were included in the private review copy sent to `Assistant-Review`. Part B below was held back until `Assistant-Review` recorded an initial assessment.

- **Check Results Summary:** `PASS: T-01, T-02, T-03 | NOT RUN: T-04, RB-01 | FAIL: None`
- **Rollback Test Status (`RB-01`):** `NOT RUN` — Interactive Windows 11 x64 test VM unavailable in authoring environment; downgrade recovery from `SPLC-150-C01` to `v1.4.2` has not been executed.
- **Gaps, Missing Checks & Known Risks:**
  - `T-04` (`NOT RUN`): Windows 11 upgrade migration has not been executed end-to-end; pre-install vs. post-migration custom settings preservation and notebook access remain unverified on the compiled Windows installer.
  - `RB-01` (`NOT RUN`): Downgrade recovery to `v1.4.2` and restoration of `settings.json.v142.bak` have not been tested on a migrated profile.
- **Public-Surface Impact:** `Public Repo / Public Release` — Pre-Push Public Hygiene author pre-check completed in `06-public-publishing-checklist.md` (zero exposures observed on local candidate tree and commits `9d12a40b6713e8fc42a915d680e37b24c105fa86..c84e2b1f09a763d548e210bcf671a325d9840e76`; independent Gate 1 hygiene review pending; PR submission, hosted CI, merge, and release remain separately `HELD` / `NOT RUN`).
- **Boundary Confirmation:** Confirmed zero production systems, public pushes, PR creations, published release tags, excluded modules, or real user data were accessed or modified.

`Signed: Assistant-Build | 2026-12-15`

---

## Author Handoff — Part B: Author Narrative Summary (Hold Back Until Reviewer Initial Assessment)
> **Hold-Back Notice:** Withheld from `Assistant-Review`'s blind first-pass copy until initial assessment was recorded in `REV-014`.

- **Summary of Implementation Approach:**
  - Implemented offline HTML exporter with inline stylesheet, strict `<script>` / `<iframe>` / `on*` attribute sanitization, and normalized local image embedding.
  - Added "Export as HTML..." to the File menu.
  - Added settings migration that writes `settings.json.v142.bak` atomically before adding `export.defaultTheme`.
  - Added 6 unit tests covering HTML sanitization, missing image fallback, and Windows/POSIX path separators.
- **Notes for Reviewer (Post-Initial-Assessment Only):**
  - Keep `SPLC-150-C01` bytes frozen while arranging the isolated Windows 11 VM for `T-04` and `RB-01` so an append-only addendum remains eligible if no code changes are needed.
