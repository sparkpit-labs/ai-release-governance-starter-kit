# Independent Review: <REV-ID> — <WO-ID> — <CAND-ID>

> **Authority Notice:** Independent review is advisory only. Reviewers cannot authorize merging to a release branch or publishing to production.

## Review Metadata & Independence Declaration

| Field | Value |
| :--- | :--- |
| **Review ID** | `<REV-ID>` |
| **Work Order** | `<WO-ID>` |
| **Candidate ID** | `<CAND-ID>` |
| **Author** | `<Author Name or Role>` |
| **Independent Reviewer** | `<Distinct Non-Author Name or Role>` |
| **Review Date** | `YYYY-MM-DD` |
| **Independence Declaration** | `<Confirm distinct non-author with zero authoring participation, zero shared authoring history, and initial assessment recorded before viewing author's persuasive summary or suggested verdict. If independent review is unavailable, record that limitation and keep release on HOLD.>` |

## Exact Candidate Reviewed (Must Match Work Order & Build Logs Exactly)

| Field | Value |
| :--- | :--- |
| **Build ID & Evidence Ref** | `<Build number / CI run / artifact manifest reference>` |
| **Verification Environment** | `<Platform(s) — Isolated Non-Production Test / CI>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION>` |

**Reviewed Commit (Full 40-char SHA):**
```text
<40-char-candidate-commit-sha>
```

**Reviewed Artifact Filename:**
```text
<exact-artifact-filename>
```

**Reviewed Artifact SHA-256 (64-char):**
```text
<64-char-artifact-sha256>
```

## Evidence Inspected
- Approved Work Order (`<WO-ID>`) and acceptance criteria (`T-01`–`T-N`).
- Exact base (`<40-char-baseline-sha>`) to candidate (`<40-char-candidate-sha>`) diff.
- Redacted original build logs, test outputs, and artifact checksum manifest (`<Build Ref>`).

## Independent Verification & Check Reconciliation
Use explicit states only: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`.

| Review Area / Check | Result | Independent Evidence Observed |
| :--- | :--- | :--- |
| **Candidate identity match** | `PASS / FAIL` | `<Confirm 40-char commit, filename, and 64-char SHA-256 match manifest and Work Order>` |
| **Scope & boundaries** | `PASS / FAIL` | `<Confirm diff stays inside Included items; zero Excluded edits>` |
| **Correctness & edge cases** | `PASS / FAIL` | `<Inspect logic, failure modes, and input safety>` |
| **Privacy & sensitive-data hygiene** | `PASS / FAIL` | `<Confirm zero credentials, secrets, local private paths, or real user data>` |
| **Test integrity** | `PASS / FAIL` | `<Confirm existing tests were not weakened, skipped, or deleted>` |
| **Test vs. Production separation** | `PASS / FAIL` | `<Confirm non-production verification environment and synthetic data only>` |
| **Required check `T-01`** | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Observed raw build evidence>` |
| **Required check `T-02`** | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Observed raw test suite evidence>` |
| **Required check `T-03`** | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Observed raw smoke check evidence>` |
| **Required check `T-04`** | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Observed raw upgrade/migration evidence or NOT VERIFIED>` |

## Findings

| Finding ID | Severity | Reference | Description & Requested Correction |
| :--- | :--- | :--- | :--- |
| `R-01` | `Release Blocker / Non-Blocking` | `<Check ID or file:line>` | `<Specific defect or missing verification and exact correction required>` |

## Separate Review Outcomes
Never combine code quality, verification completeness, and release authority into a single label.

| Decision | Outcome | Permitted Values |
| :--- | :--- | :--- |
| **Code Review** | `<Outcome>` | `PASS` / `CHANGES REQUIRED` / `INSUFFICIENT EVIDENCE` |
| **Required Verification** | `<Outcome>` | `COMPLETE` / `INCOMPLETE` / `FAILED` |
| **Production Release Authority** | `NONE — PENDING HUMAN SIGN-OFF` | Reviewers cannot authorize release |

**Release Recommendation (Advisory):** `APPROVE` / `HOLD` / `REJECT` — `<1-sentence summary of what remains open, if anything>`

`Signed: <Independent Reviewer Name or Role> | YYYY-MM-DD`

---

## Append-Only Evidence Addendum (Identical Candidate Bytes & Existing PASS Code Review Only)

> **Strict Eligibility Preconditions — ALL THREE Required:**
> 1. **Genuinely identical candidate bytes:** Exact same 40-char commit SHA **AND** exact same 64-char artifact SHA-256 as `<REV-ID>` above. If the 64-char SHA-256 changed (same-version rebuild) or commit SHA changed, **DO NOT use this addendum**—create a new candidate directory (e.g., `candidate-02/`) and perform an artifact-focused (or full) independent review.
> 2. **Existing `Code Review = PASS`:** `<REV-ID>` above already recorded `Code Review: PASS`. **Never use an evidence-only addendum to promote `CHANGES REQUIRED` or `INSUFFICIENT EVIDENCE` to `PASS`, or to silently resolve unrelated review findings.**
> 3. **Missing verification is the sole outstanding issue:** Zero unresolved code or non-verification blockers remain.
>
> **Contradiction / Reassessment Rule:** If newly supplied evidence reveals a defect or contradicts an earlier code review conclusion, stop using this addendum, record `Code Review: CHANGES REQUIRED` (or open a new review), and return to the author.

- **Addendum Date:** `YYYY-MM-DD`
- **Independent Reviewer:** `<Distinct Non-Author Name or Role>`
- **Precondition Verification:**
  - **Prior Code Review Outcome Carried Forward from `<REV-ID>`:** `<Copy actual prior outcome — must be PASS>`
  - **Missing Verification Is Sole Outstanding Issue:** `YES` / `NO (STOP — do not use addendum)`
  - **40-char Commit SHA:** `<40-char-candidate-commit-sha>` — Identical to `<REV-ID>`: `YES`
  - **Exact Artifact Filename:** `<exact-artifact-filename>` — Identical to `<REV-ID>`: `YES`
  - **64-char Artifact SHA-256:** `<64-char-artifact-sha256>` — Identical to `<REV-ID>`: `YES`
- **Newly Verified Evidence:** `<Check ID(s) and raw test records independently inspected>`
- **Contradiction Check:** Did new evidence contradict any earlier code review conclusion? `NO` / `YES (STOP — reassess Code Review)`
- **Updated Separate Outcomes:**
  - **Code Review (Carried Forward from `<REV-ID>`):** `<Actual carried-forward outcome — never auto-promoted>`
  - **Required Verification:** `COMPLETE` / `INCOMPLETE` / `FAILED`
  - **Unresolved Release Blockers:** `NONE` / `<List remaining blockers>`
  - **Production Release Authority:** `NONE — PENDING HUMAN SIGN-OFF`

`Signed: <Independent Reviewer Name or Role> | YYYY-MM-DD`
