# Work Order: <WO-ID> — <Short Title>

## Identification & Responsibility

| Field | Value |
| :--- | :--- |
| **Work Order ID** | `<WO-ID>` |
| **Date Opened** | `YYYY-MM-DD` |
| **Status** | `Draft` / `In Progress` / `Ready for Review` / `Blocked` / `Closed` |
| **Primary Owner (Single)** | `<Author name or assistant role>` |
| **Contributors / Tools** | `<Optional helper tools or CI runner>` |
| **Human Approver** | `<Eligible non-author human maintainer name>` |
| **Verification Environment** | `<Local development and isolated non-production test/CI systems>` |
| **Intended Deployment Environment** | `<Platform(s) — PRODUCTION (requires Human Release Sign-Off)>` |
| **Baseline Version** | `<vX.Y.Z-prev>` |
| **Proposed Version** | `<vX.Y.Z>` |
| **Working Branch** | `<branch-name>` |

**Baseline Commit (Full 40-char SHA):**
```text
<40-char-baseline-commit-sha>
```

## Objective
<1–2 concise sentences stating the intended user-facing result.>

## Scope Boundaries
- **Included:**
  - `<Specific module, feature, or behavior to change>`
  - `<Required tests or documentation included>`
- **Excluded (Do Not Touch):**
  - `<Unrelated modules, auto-updaters, signing keys, production deployment, release publishing, historical tags>`

## Acceptance Criteria & Required Evidence
Every required check must end with one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`. A missing result is never interpreted as a pass. If a replacement installer is built (`candidate-02/`), also record applicable rollback and recovery verification results here.

| ID | Required Check | Verification Environment | Required Evidence | Author Result | Evidence Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | `<Artifact builds cleanly>` | `<Isolated CI / Test>` | `<Build ID, log ref, exact filename + 64-char SHA-256>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-02 | `<Existing and new automated tests pass>` | `<Isolated CI / Test>` | `<Test command + exact pass/fail count + log ref>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-03 | `<Functional / offline / security smoke check>` | `<Isolated Test Env>` | `<Recorded check output and observation>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |
| T-04 | `<Installer / upgrade / data-preservation check>` | `<Isolated Non-Prod VM>` | `<Pre/post state comparison + execution log>` | `PASS / FAIL / NOT RUN / NOT VERIFIED` | `<Ref>` |

## Stop Conditions
Stop work immediately and escalate to the Human Approver instead of improvising if:
- Any required change crosses into Excluded work, production systems, or release publishing.
- Any real user data, secret, token, or private credential appears in diffs, fixtures, or logs.
- Any existing test fails and the only apparent fix is weakening, skipping, or deleting it.
- A required verification environment is unavailable (record `NOT RUN` honestly; never fabricate or waive it).

## Work Approval (Authorizes Implementation Only)
> **Separation Notice:** Approving this work order authorizes implementation and non-production verification within the approved scope below. It is separate from the author's handoff signature below and does **not** authorize merging to a release branch, tagging, or production release (which require a separate Human Release Sign-Off in `03-human-release-signoff.md`).

- **Approved By (Human Approver):** `<Human Approver Full Name>`
- **Work Approval Date:** `YYYY-MM-DD`
- **Approved Scope:** `<State the exact authorized scope—e.g., Objective, Included/Excluded Scope Boundaries, Acceptance Criteria T-01–T-N, and Stop Conditions above, limited to Verification Environment work only>`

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

## Author Handoff
- **Summary of Changes:** `<2–4 concise factual bullets>`
- **Gaps, Missing Checks & Risks:** `<Explicitly list every NOT RUN or NOT VERIFIED check and residual risk>`
- **Boundary Confirmation:** Confirm no production systems, published tags, or real credentials were accessed.

`Signed: <Author Name or Role> | YYYY-MM-DD`
