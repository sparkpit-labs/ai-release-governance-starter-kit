# DECISION: <APPROVE | HOLD | REJECT>

> **Authority Notice:** Only an eligible **non-author human maintainer** may complete this production release authorization. Neither a green build nor an independent review grants release authority. An author cannot independently approve their own contribution (if a solo human personally authored the change and no independent human approver is available, record that limitation and keep release on `HOLD`). A blank, contradictory, or incomplete decision is treated as `HOLD`.

## Release Decision Summary

| Field | Value |
| :--- | :--- |
| **Product** | `<Product Name>` |
| **Proposed Version** | `<vX.Y.Z>` |
| **Candidate ID** | `<CAND-01>` |
| **Build ID & Evidence Ref** | `<Build number / CI run reference>` |
| **Work Order** | `<WO-ID>` |
| **Independent Review** | `<REV-ID>` *(Evidence Addendum: `<None / Addendum date>`)* |
| **Code Review Outcome** | `PASS` / `CHANGES REQUIRED` / `INSUFFICIENT EVIDENCE` |
| **Required Verification** | `COMPLETE` / `INCOMPLETE` / `FAILED` |
| **Unresolved Release Blockers** | `NONE` / `<List blocker IDs>` |
| **Production Release** | `APPROVE` / `HOLD` / `REJECT` |
| **Verification Environment** | `<Platform(s) — Isolated Non-Production Test / CI>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION>` |
| **Passed Checks** | `<e.g., T-01, T-02, T-03>` |
| **Failed or Missing Checks** | `<e.g., T-04 (NOT RUN)>` |
| **Previous Known-Good Version** | `<vX.Y.Z-prev>` |
| **Rollback Test Result** | `PASS` / `FAIL` / `NOT RUN` *(rollback must be tested before release approval with recorded evidence; `NOT RUN` or `FAIL` means `HOLD`)* |
| **Human Approver (Non-Author)** | `<Eligible Human Approver Full Name>` |
| **Decision Date** | `YYYY-MM-DD` |

## Mandatory Production Approval Eligibility Rule
Applies identically to **both** the initial decision above and any append-only subsequent decision below. **`APPROVE` is permitted ONLY when ALL seven conditions are met:**
1. `Code Review` = `PASS`.
2. `Required Verification` = `COMPLETE`.
3. Every required check (`T-01`–`T-N`) = `PASS` (zero `FAIL`, `NOT RUN`, or `NOT VERIFIED`).
4. Zero unresolved release blockers.
5. Confirmed exact candidate identity (40-char commit SHA, filename, 64-char SHA-256, build reference).
6. Tested rollback readiness: rollback must be tested before release approval, with the known-good artifact identity, triggers, recovery steps, test result (`PASS`), and evidence recorded (`NOT RUN` or `FAIL` means `HOLD`).
7. Independent non-author review completed and eligible non-author human approver signs.

**If any condition is unmet, `APPROVE` is unavailable—record `HOLD` or `REJECT` as appropriate.**

## Exact Candidate Identity (Do Not Abbreviate)

**Candidate Commit (Full 40-char SHA):**
```text
<40-char-candidate-commit-sha>
```

**Exact Artifact Filename:**
```text
<exact-artifact-filename>
```

**Complete Artifact SHA-256 (64-char):**
```text
<64-char-artifact-sha256>
```

**Verification Environment:** `<Platform(s) — Isolated Non-Production Test / CI>`  
**Intended Deployment Environment:** `<Platform(s) — PRODUCTION>`

## Decision Rationale
<2–4 sentences explaining why this exact candidate is approved, held, or rejected. Explicitly state whether merging, tagging, or publishing is authorized or prohibited.>

## Conditions to Reconsider HOLD (Required if HOLD)
1. `<Exact missing test(s) to execute in the isolated Verification Environment against the exact candidate artifact verified by its full 64-char SHA-256>`
2. `<Exact pre/post checks, rollback recovery test (if NOT RUN or FAIL), and raw evidence records required>`
3. **Independent Verification Before Human Reconsideration:**
   - **If candidate bytes are unchanged AND prior `Code Review` is already `PASS` with missing verification as the sole issue:** Submit the new raw evidence to the Independent Reviewer to complete the **Append-Only Evidence Addendum** in `<REV-ID>`.
   - **If prior `Code Review` is `CHANGES REQUIRED` or `INSUFFICIENT EVIDENCE`:** Do **not** use an evidence-only addendum; resolve findings and complete a fresh independent review.
   - **If the artifact is rebuilt with a different 64-char SHA-256** (same version and commit): Do **not** use the unchanged-candidate addendum. Follow the **Candidate Replacement & Rebuild Rules** in `README.md`—create a new candidate directory (`candidate-02/`), repeat build, artifact, installer/upgrade, smoke, and applicable rollback/recovery verification (recorded in `candidate-02/01-work-order.md`, reconciled in `candidate-02/02-independent-review.md`, and confirmed in `candidate-02/03-human-release-signoff.md`), obtain an artifact-focused independent review, and issue a fresh human decision.
   - **If source code changes (new 40-char commit SHA):** Create a new candidate directory and repeat required verification and independent review.
4. Preserve this original `HOLD` decision intact; append a new dated human decision (for an unchanged candidate meeting all seven eligibility conditions) or record a new decision under the new candidate directory.

> **Same-Version Rebuild Rule (See `README.md` — Candidate Replacement & Rebuild Rules):** **A different 64-char SHA-256 always invalidates the previous artifact authorization.** Never overwrite an earlier candidate's decision.

## Rollback Plan & Verification (Must Be Tested Before Any Production Approval)

**Rollback Target (Previous Known-Good Release):**
```text
Version: <vX.Y.Z-prev>
Immutable Tag: <vX.Y.Z-prev>
Commit (40-char): <40-char-prev-commit-sha>
Artifact: <exact-prev-artifact-filename>
SHA-256 (64-char):
<64-char-prev-artifact-sha256>
```

- **Retrieval Location:** `<Immutable release URL or verified archived release record ID/path>`
- **Compatibility & Data Preservation Notes:** `<Document file/schema/config backward compatibility and exact user data protection/recovery steps>`
- **Rollback Triggers:**
  - `<Confirmed crash, broken user data access, corrupted settings/migration, or security defect>`
- **Recovery Steps (Preserve History — Never Move or Delete Historical Release Tags):**
  1. Suspend or mark `<vX.Y.Z>` withdrawn without deleting or force-moving existing Git tags.
  2. Restore the verified `<vX.Y.Z-prev>` download after confirming its 64-char SHA-256 matches above.
  3. Preserve current user data before recovery; provide clear downgrade and backup-restoration instructions.
  4. For source rollback on the main branch, create a forward `git revert` commit for a new patch release (`<vX.Y.Z+1>`).
- **Rollback Test Rule:** Rollback must be tested before release approval. Record the result (`PASS` / `FAIL` / `NOT RUN`) and evidence below; `NOT RUN` or `FAIL` means `HOLD`.
- **Rollback Test Result:** `PASS` / `FAIL` / `NOT RUN`
- **Rollback Test Procedure & Evidence:** `<Verify restored installer 64-char SHA-256 and confirm clean launch, data access, and preserved settings on an isolated test profile. Record test date, verification environment, observed outcome, and evidence reference here (and in the replacement candidate's work order and independent review after any rebuild).>`

## Human Approver Signature
*(Only an eligible non-author human approver may sign below.)*

`Signed: <Eligible Human Approver Full Name> | YYYY-MM-DD`

---

## Append-Only Subsequent Human Decision (Identical Candidate Bytes Only)
*(Use only when reconsidering a HOLD for the exact same 40-char commit SHA and 64-char artifact SHA-256 after an eligible Independent Reviewer Evidence Addendum has been signed. A subsequent decision **cannot bypass** any of the seven Mandatory Production Approval Eligibility conditions above. Never edit or delete the original HOLD. For any changed commit or artifact hash, create a new candidate directory instead.)*

- **Subsequent Decision:** `APPROVE` / `HOLD` / `REJECT`
- **Decision Date:** `YYYY-MM-DD`
- **Verified Unchanged Candidate:** Commit `<40-char-sha>` | SHA-256 `<64-char-sha256>`
- **Independent Reviewer Addendum Referenced:** `<REV-ID Addendum date & reviewer>`
- **Eligibility Confirmation (All Must Hold for `APPROVE`):**
  - **Code Review Outcome:** `PASS` / `CHANGES REQUIRED` / `INSUFFICIENT EVIDENCE`
  - **Required Verification Outcome:** `COMPLETE` / `INCOMPLETE` / `FAILED`
  - **Every Required Check (`T-01`–`T-N`) = `PASS`:** `YES` / `NO`
  - **Unresolved Release Blockers:** `NONE` / `<List>`
  - **Rollback Test Result (`PASS` required; `NOT RUN` or `FAIL` means `HOLD`):** `PASS` / `FAIL` / `NOT RUN` *(Evidence ref: `<Ref>`)*
- **Rationale:** `<Why HOLD is lifted or maintained>`

`Signed: <Eligible Human Approver Full Name> | YYYY-MM-DD`
