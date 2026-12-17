# HOLD — DO NOT SHIP

> **Synthetic Illustration Notice:** All identities, commit hashes, artifact checksums, build runs, and test outputs in this example are 100% fictional.  
> **Authority Notice:** Only an eligible non-author human approver may complete this production release authorization (an author cannot independently approve their own contribution). A blank, contradictory, or incomplete decision is treated as `HOLD`.

## Release Decision Summary

| Field | Value |
| :--- | :--- |
| **Product** | `SPL Cinderleaf` |
| **Proposed Version** | `v1.5.0` |
| **Candidate ID** | `SPLC-150-C01` |
| **Build ID & Evidence Ref** | `Build 482 — Artifact Manifest C01 (2026-12-15T14:18:00Z)` |
| **Work Order** | `WO-014` |
| **Independent Review** | `REV-014` *(Evidence Addendum: None yet)* |
| **Code Review Outcome** | `PASS` |
| **Required Verification** | `INCOMPLETE` |
| **Unresolved Release Blockers** | `R-01` (`T-04` missing) |
| **Production Release** | `HOLD` |
| **Verification Environment** | `Isolated non-production Windows 11 x64 CI and test VM` |
| **Intended Deployment Environment** | `Windows 11 x64 — PRODUCTION` |
| **Passed Checks** | `T-01`, `T-02`, `T-03` |
| **Failed or Missing Checks** | `T-04` (`NOT RUN` — Windows 11 upgrade from `v1.4.2`) |
| **Previous Known-Good Version** | `v1.4.2` |
| **Rollback Test Result** | `NOT RUN` *(rollback recovery test not yet executed; `NOT RUN` or `FAIL` means `HOLD`)* |
| **Human Approver (Non-Author)** | `Maya Chen` *(Author: `Assistant-Build`; Reviewer: `Assistant-Review`)* |
| **Decision Date** | `2026-12-15` |

## Mandatory Production Approval Eligibility Check
Per `README.md`, `APPROVE` is unavailable unless **all seven conditions** hold (applies to both this initial decision and any append-only subsequent decision below): `Code Review = PASS`, `Required Verification = COMPLETE`, every required check = `PASS`, zero unresolved release blockers, confirmed candidate identity, tested rollback readiness (rollback must be tested before release approval, with result `PASS` and evidence recorded; `NOT RUN` or `FAIL` means `HOLD`), and independent review + eligible non-author human sign-off.

**Current status:** **Ineligible for `APPROVE`** (`Required Verification = INCOMPLETE`, `T-04 = NOT RUN`, blocker `R-01` unresolved, and `Rollback Test Result = NOT RUN` — `HOLD` required).

## Exact Candidate Identity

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

**Verification Environment:** `Isolated non-production Windows 11 x64 CI and test VM`  
**Intended Deployment Environment:** `Windows 11 x64 — PRODUCTION`

## Decision Rationale
The build and independent code review (`REV-014`) passed with zero code defects. However, required verification is `INCOMPLETE` because `T-04` has not run and release blocker `R-01` remains open, and the rollback recovery test is `NOT RUN` (rollback must be tested before release approval with a recorded `PASS` result and evidence; `NOT RUN` or `FAIL` means `HOLD`). Existing Windows users could still encounter lost custom preferences, inaccessible notebooks during installer migration, or an unverified downgrade path.

No merge to `main`, release tag, or public distribution is authorized for `SPLC-150-C01`.

## Conditions to Reconsider HOLD (Identical Candidate `SPLC-150-C01`)
1. Confirm the exact `SPLC-150-C01` installer `SPL-Cinderleaf-1.5.0-rc1-win-x64.exe` matches complete SHA-256 `7b4e921da602fc3851b790e4c6a82d135f09bc74e2186a93d5074ec86fb091a2`.
2. Prepare an isolated, non-production Windows 11 x64 test machine with verified `v1.4.2` (`SPL-Cinderleaf-1.4.2-win-x64.exe`, SHA-256 `5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39`).
3. Create 10 synthetic test notes and **record exact pre-upgrade custom settings values** in `settings.json` before installation (for example: `theme: "slate-dark"`, `editor.fontSize: 15`, `autosaveIntervalSec: 30`, and `defaultNotebookDir: "%USERPROFILE%\\Documents\\TestVault"`).
4. Run the `SPLC-150-C01` upgrade installer and capture execution logs.
5. **Explicitly compare post-migration `settings.json` values against the recorded pre-upgrade values** to prove every custom setting survived migration intact alongside the new `export.defaultTheme` key (creating `settings.json.v142.bak` alone is insufficient evidence of preservation). Also verify `settings.json.v142.bak` exists, all 10 synthetic notes open cleanly, and offline HTML export succeeds with embedded images.
6. Execute the **rollback recovery test** on the isolated Windows 11 test profile upgraded to `SPLC-150-C01`: verify the restored `SPL-Cinderleaf-1.4.2-win-x64.exe` 64-char SHA-256 (`5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39`), downgrade the `v1.5.0` test profile to `v1.4.2`, restore `settings.json.v142.bak`, and confirm clean launch, full access to all 10 synthetic notes, and exact restoration of the recorded custom preferences. Record the rollback test result (`PASS` required; `NOT RUN` or `FAIL` means `HOLD`) and raw evidence.
7. Attach the pre/post settings comparison table, execution log, rollback test result and evidence, and supporting evidence to the `candidate-01/` record.
8. Submit the new raw evidence to an independent non-author reviewer to inspect and sign the **Append-Only Evidence Addendum** in `REV-014`—confirming identical `SPLC-150-C01` bytes (`c84e2b1f09a763d548e210bcf671a325d9840e76` and `7b4e921da602fc3851b790e4c6a82d135f09bc74e2186a93d5074ec86fb091a2`), carried-forward `Code Review = PASS` with zero contradiction to `REV-014`, `Required Verification = COMPLETE`, and `Unresolved Release Blockers = NONE`.
9. Preserve this `HOLD` record untouched and append a new dated human decision below confirming all seven Mandatory Production Approval Eligibility conditions (including `Rollback Test Result = PASS` with recorded evidence) before merging or publishing.

## Same-Version Rebuild & Replacement Rule
*(Follows the Candidate Replacement & Rebuild Rules in `README.md`.)*

- **A different 64-char SHA-256 always invalidates the previous artifact authorization.**
- If `SPLC-150-C01` is rebuilt with a different 64-char SHA-256—even at the same version `v1.5.0`, same filename, and same commit `c84e2b1f09a763d548e210bcf671a325d9840e76`—**do NOT use `REV-014`'s unchanged-candidate addendum.**
- Create a **new candidate record `SPLC-150-C02`** (`candidate-02/`), and repeat:
  - `T-01` (build manifest and new 64-char SHA-256),
  - `T-03` (offline HTML export smoke check),
  - `T-04` (Windows 11 upgrade with pre/post custom settings comparison), **and**
  - **Applicable rollback and recovery verification** (downgrading the `SPLC-150-C02` migrated profile to verified `v1.4.2`, matching `5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39`, restoring `settings.json.v142.bak`, and confirming clean launch, all 10 synthetic notes, and pre-upgrade custom preferences).
- **Where replacement recovery verification is recorded:** Record the recovery verification result in `candidate-02/01-work-order.md` (under Acceptance Criteria / recovery evidence), reconcile it in `candidate-02/02-independent-review.md`, and confirm the `Rollback Test Result` and `Rollback Test Evidence` under `Rollback Plan & Verification` in `candidate-02/03-human-release-signoff.md`.
- Carry forward `T-02` only if source, dependency, and test inputs are confirmed unchanged and justified by the independent reviewer (otherwise rerun `T-02`). Obtain an **artifact-focused independent review** of `SPLC-150-C02` and issue a fresh human release decision meeting all seven approval eligibility conditions.
- If source code changes (new 40-char commit SHA), create a new candidate record and repeat required verification and full independent review.
- `SPLC-150-C01`'s `HOLD` remains permanently preserved in the historical record.

## Rollback Plan & Verification (Must Be Tested Before Any Production Approval)

**Rollback Target (Previous Known-Good Release):**
```text
Version: v1.4.2
Immutable Tag: v1.4.2
Commit (40-char): 9d12a40b6713e8fc42a915d680e37b24c105fa86
Artifact: SPL-Cinderleaf-1.4.2-win-x64.exe
SHA-256 (64-char):
5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39
```

- **Retrieval Location:** Fictional archived release record `FP-142-STABLE` (immutable tag `v1.4.2`).
- **Compatibility & Data Preservation Notes:** `.folio` notebook files are read-only during HTML export and remain fully compatible with `v1.4.2`. Preserve current user notebooks and config files before any downgrade; if preferences were altered, restore `settings.json` from `settings.json.v142.bak` inside `%APPDATA%\SPL-Cinderleaf\`.
- **Rollback Triggers:**
  - Confirmed startup failure after upgrade.
  - Previously accessible notebooks fail to open.
  - Custom preferences are lost or corrupted during migration.
  - Exported HTML unexpectedly executes embedded scripts.
- **Recovery Steps (Preserve History — Never Move or Delete Historical Release Tags):**
  1. Suspend distribution of `v1.5.0` by marking the release withdrawn/pre-release; **never delete or force-move the `v1.5.0` or `v1.4.2` Git tags.**
  2. Restore the verified `v1.4.2` download (`SPL-Cinderleaf-1.4.2-win-x64.exe`) after confirming its 64-char SHA-256 matches `5a16ce9037d8b214f690ac52e18374bd209cf865ab471390d6e852cf1047ba39`.
  3. Publish a user advisory instructing affected users to back up current notebooks, reinstall `v1.4.2`, and restore `settings.json` from `settings.json.v142.bak` if needed.
  4. On `main`, never force-push; create a clean forward `git revert` commit and release any fix as a new version (`v1.5.1`).
- **Rollback Test Rule:** Rollback must be tested before release approval. Record the result (`PASS` / `FAIL` / `NOT RUN`) and evidence below; `NOT RUN` or `FAIL` means `HOLD`.
- **Rollback Test Result:** `NOT RUN` *(keeps `SPLC-150-C01` on `HOLD`)*
- **Rollback Test Evidence:** None yet — interactive Windows 11 x64 test VM unavailable during initial authoring; downgrade recovery from `SPLC-150-C01` to `v1.4.2` has not been executed.
- **Required Rollback Test Procedure:** On an isolated Windows 11 test profile, verify the restored `SPL-Cinderleaf-1.4.2-win-x64.exe` 64-char SHA-256, downgrade a test `v1.5.0` profile, restore `settings.json.v142.bak`, and confirm clean launch, full access to all 10 synthetic notes, and exact restoration of the recorded custom preferences. Record the observed result and evidence reference here before reconsidering `HOLD` *(and for any rebuilt candidate `SPLC-150-C02`, record the re-run recovery verification result in `candidate-02/01-work-order.md`, `candidate-02/02-independent-review.md`, and `candidate-02/03-human-release-signoff.md`)*.

## Human Approver Signature
`Signed: Maya Chen | 2026-12-15`

---

## Append-Only Subsequent Human Decision (Identical Candidate Bytes Only)

*Status: No subsequent decision appended yet. Reserved strictly for reconsidering `SPLC-150-C01` after `T-04` passes on identical bytes, the rollback recovery test passes with recorded evidence (`NOT RUN` or `FAIL` means `HOLD`), an independent reviewer signs `REV-014`'s eligible Append-Only Evidence Addendum, and all seven Mandatory Production Approval Eligibility conditions are explicitly verified and recorded (a subsequent decision cannot bypass initial approval requirements). Original `HOLD` above remains permanently preserved.*
