# Work Order: <WO-ID> — <Short Title>

## Identification & Responsibility

| Field | Value |
| :--- | :--- |
| **Work Order ID** | `<WO-ID>` |
| **Date Opened** | `YYYY-MM-DD` |
| **Status** | `Draft` / `In Progress` / `Ready for Review` / `Blocked` / `Closed` |
| **Primary Owner (Single)** | `<Author name or assistant role>` |
| **Contributors / Tools** | `<Optional helper tools or CI runner>` |
| **Independent Reviewer (Non-Author)** | `<Assigned distinct non-author reviewer name or role>` |
| **Human Approver (Non-Author)** | `<Eligible non-author human maintainer name>` |
| **Repository & Working Branch** | `<repo-name> — <branch-name>` |
| **Verification Environment** | `<Local development and isolated non-production test/CI systems>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION (requires Human Release Sign-Off)>` |
| **Baseline Version** | `<vX.Y.Z-prev>` |
| **Proposed Version** | `<vX.Y.Z>` |

**Baseline Commit (Full 40-char SHA):**
```text
<40-char-baseline-commit-sha>
```

## Objective
<1–2 concise sentences stating the intended user-facing or operational result.>

## Scope Boundaries
- **Included:**
  - `<Specific module, feature, or behavior to change>`
  - `<Required tests or documentation included>`
- **Excluded (Do Not Touch):**
  - `<Unrelated modules, protected files, auto-updaters, signing keys, public pushes, PR creation, production deployment, release publishing, historical tags>`

## Acceptance Criteria & Required Evidence
Every required check must end with one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`. A missing result is never interpreted as a pass. Include rollback verification (`RB-01`) explicitly here (and in Part A below) so the first-pass independent review packet always carries factual rollback status.

| ID | Required Check | Verification Environment | Required Evidence | Author Result | Evidence Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | `<Artifact builds cleanly>` | `<Isolated CI / Test>` | `<Build ID, log ref, exact filename + 64-char SHA-256>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-02 | `<Existing and new automated tests pass>` | `<Isolated CI / Test>` | `<Test command + exact pass/fail/skip count + log ref>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-03 | `<Functional / offline / security smoke check>` | `<Isolated Test Env>` | `<Recorded check output and observation>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-04 | `<Installer / upgrade / data-preservation check>` | `<Isolated Non-Prod VM>` | `<Pre/post state comparison + execution log>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| RB-01 | `<Rollback recovery check to previous known-good version>` | `<Isolated Non-Prod Env>` | `<Restored artifact 64-char SHA-256 + clean launch + data/settings recovery log>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |

## Stop Conditions
Stop work immediately and escalate to the Human Approver instead of improvising if:
- Any required change crosses into Excluded work, protected assets, public pushes, PR creation, production systems, spending, external communication, or release publishing.
- Any real user data, secret, token, or private credential appears in diffs, fixtures, or logs.
- Any existing test fails and the only apparent fix is weakening, skipping, or deleting it.
- A required verification environment is unavailable (record `NOT RUN` honestly; never fabricate or waive it).

## Work Approval (Authorizes Implementation Only)
> **Separation Notice:** Approving this work order authorizes implementation and non-production verification within the approved scope below. It is separate from the author's handoff signature below and does **not** authorize pushing a public branch, opening a PR, merging to a release branch, tagging, or production release (each requires its own explicit human authorization, culminating in `03-human-release-signoff.md`).

- **Approved By (Human Approver):** `<Human Approver Full Name>`
- **Work Approval Date:** `YYYY-MM-DD`
- **Approved Scope:** `<State the exact authorized scope—e.g., Objective, Included/Excluded Scope Boundaries, Acceptance Criteria T-01–T-N and RB-01, and Stop Conditions above, limited to Verification Environment work only>`

`Work Approved: <Human Approver Full Name> | YYYY-MM-DD`

## Exact Candidate Identity (Complete Before Requesting Review)
Do not abbreviate commits or checksums. Author Handoff, Independent Review, and Human Release Sign-Off must cite this exact candidate.

| Field | Value |
| :--- | :--- |
| **Candidate ID** | `<CAND-01>` |
| **Build ID & Evidence Ref** | `<Build number / CI workflow run / build log reference>` |
| **Verification Environment** | `<Platform(s) — Isolated Non-Production Test / CI>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION>` |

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

## Author Handoff — Part A: Factual Status, Gaps & Boundary Confirmation
> **Blind First-Pass Review Rule:** Include **everything above and all of Part A** in the reviewer's private first-pass copy so the reviewer receives every factual check result, missing check, known risk, rollback status, and boundary confirmation. Keep this signed original intact. Hold back **Part B** below (and any suggested verdict or earlier review conclusions) until the independent reviewer records an initial assessment.

- **Check Results Summary:** `<e.g., PASS: T-01, T-02, T-03 | NOT RUN: T-04, RB-01 | FAIL: None>`
- **Rollback Test Status (`RB-01`):** `PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED` — `<Brief factual note and evidence ref, or reason not run/unverified>`
- **Gaps, Missing Checks & Known Risks:** `<Explicitly list every NOT RUN, NOT VERIFIED, or FAIL item and residual risk>`
- **Public-Surface Impact:** `Public Repo / Public Release` or `Private Only` *(if public, note whether Pre-Push Public Hygiene Verification in `06-public-publishing-checklist.md` was run; hygiene verification never authorizes pushing, opening a PR, merging, or releasing)*
- **Boundary Confirmation:** Confirm no production systems, published tags, public pushes, excluded files, or real credentials were accessed or modified.

`Signed: <Author Name or Role> | YYYY-MM-DD`

---

## Author Handoff — Part B: Author Narrative Summary (Hold Back Until Reviewer Initial Assessment)
> **Hold-Back Notice:** Omit this section from the reviewer's blind first-pass copy until the independent reviewer records an initial assessment from the work order, diff, raw logs, and Part A above.

- **Summary of Implementation Approach:**
  - `<2–4 concise factual bullets explaining what changed and why>`
- **Notes for Reviewer (Post-Initial-Assessment Only):**
  - `<Optional context, trade-offs, or follow-up items>`
