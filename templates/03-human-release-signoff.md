# DECISION: <APPROVE | HOLD | REJECT>

> **Authority Notice:** Only an eligible **non-author human maintainer** may complete this production release authorization. Neither a green build, passing public hygiene, passing hosted CI, nor an independent review grants release authority. Non-author approval is unconditional: an author can never independently approve their own contribution (if a solo human personally authored the change and no eligible independent human approver is available, record that limitation and keep release on `HOLD`). A blank, contradictory, or incomplete decision is treated as `HOLD`.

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
| **Public Hygiene Verification (`06`)** | `PASS` / `FAIL` / `INCOMPLETE` / `NOT APPLICABLE (Private Only)` *(advisory privacy/hygiene check only; never authorizes push, PR, merge, or release)* |
| **Public Push / PR Authorization** | `AUTHORIZED` / `HELD` / `NOT APPLICABLE` *(separate human grant; allows opening a PR / running hosted CI without authorizing merge or release)* |
| **Hosted Verification (Post-PR CI)** | `PASS` / `FAIL` / `NOT RUN` / `NOT APPLICABLE` *(passing CI never authorizes merge or release)* |
| **Public Merge Authorization** | `AUTHORIZED` / `HELD` / `REJECTED` / `NOT APPLICABLE` *(separate non-author human grant; distinct from final tagging/distribution)* |
| **Production Release** | `APPROVE` / `HOLD` / `REJECT` |
| **Verification Environment** | `<Platform(s) — Isolated Non-Production Test / CI>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION>` |
| **Independently Verified Checks** | `<e.g., T-01, T-02, T-03>` |
| **Failed, Missing, or Builder-Only Checks** | `<e.g., T-04 (NOT RUN), RB-01 (NOT RUN)>` |
| **Previous Known-Good Version** | `<vX.Y.Z-prev>` |
| **Rollback Test Result (`RB-01`)** | `PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED` *(rollback must be tested and independently verified before release approval with recorded evidence; `FAIL`, `NOT RUN`, or `NOT VERIFIED` means `HOLD`)* |
| **Human Approver (Non-Author)** | `<Eligible Human Approver Full Name>` |
| **Decision Date** | `YYYY-MM-DD` |

## Mandatory Production Approval Eligibility Rule
Applies identically to **both** the initial decision above and any append-only subsequent decision below. **`APPROVE` is permitted ONLY when ALL seven conditions are met:**
1. `Code Review` = `PASS`.
2. `Required Verification` = `COMPLETE` (builder-reported-only counts without independent inspection do not satisfy this condition).
3. Every required check (`T-01`–`T-N`) = `PASS` (zero `FAIL`, `NOT RUN`, or `NOT VERIFIED`).
4. Zero unresolved release blockers (and for public surfaces, **Public Hygiene Verification** in `06-public-publishing-checklist.md` = `PASS` for the exact outgoing candidate and metadata).
5. Confirmed exact candidate identity (40-char commit SHA, filename, 64-char SHA-256, build reference).
6. Tested rollback readiness (`RB-01`): rollback must be tested and independently verified before release approval, with the known-good artifact identity, triggers, recovery steps, test result (`PASS`), and evidence recorded (`FAIL`, `NOT RUN`, or `NOT VERIFIED` means `HOLD`).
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

- **Verification Environment:** `<Platform(s) — Isolated Non-Production Test / CI>`
- **Intended Deployment Environment:** `<Platform(s) — PRODUCTION>`
- **Gate 4 Merge-Commit Identity (If Merged Before Gate 5):** `<If Gate 4 produced a PR merge commit preserving the exact reviewed commit as parent with an identical Git tree SHA and zero file/artifact byte changes, record the merge commit 40-char SHA and identical tree SHA here alongside the reviewed commit above; if Gate 4 altered the Git tree SHA, changed any file or artifact SHA-256, or used a squash or rebase that did not preserve the reviewed commit identity (even if the Git tree SHA is identical), treat the result as a new candidate (candidate-02/) and verify/re-review before Gate 5 instead.>`

## Decision Rationale
<2–4 sentences explaining why this exact candidate is approved, held, or rejected. Explicitly state whether public branch push / PR submission, merging, tagging, or distribution is authorized or prohibited.>

## Conditions to Reconsider HOLD (Required if HOLD)
1. `<Exact missing test(s) to execute in the isolated Verification Environment against the exact candidate artifact verified by its full 64-char SHA-256>`
2. `<Exact pre/post checks, rollback recovery test RB-01 (if FAIL, NOT RUN, or NOT VERIFIED), hosted CI checks (if PR separately authorized), public-hygiene re-check for outgoing PR/release metadata, and raw evidence records required>`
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
- **Rollback Test Rule (`RB-01`):** Rollback must be tested and independently verified before release approval. Record the result (`PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED`) and evidence below; `FAIL`, `NOT RUN`, or `NOT VERIFIED` means `HOLD`.
- **Rollback Test Result:** `PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED`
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
  - **Public Hygiene Verification (`06`, if public):** `PASS` / `NOT APPLICABLE (Private Only)`
  - **Public Merge Authorization (if separate):** `AUTHORIZED` / `HELD` / `NOT APPLICABLE`
  - **Rollback Test Result (`RB-01`; `PASS` required; `FAIL`, `NOT RUN`, or `NOT VERIFIED` means `HOLD`):** `PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED` *(Evidence ref: `<Ref>`)*
- **Rationale:** `<Why HOLD is lifted or maintained>`

`Signed: <Eligible Human Approver Full Name> | YYYY-MM-DD`
