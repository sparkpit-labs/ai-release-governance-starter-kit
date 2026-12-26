# Operating Procedures & Change Control: <Project / Team Name>

> **Core Rule:** No change to an active procedure is effective or enforceable until (1) a documented **Impact Study** is completed and independently reviewed by a non-author, and (2) an eligible non-author **Human Approver** approves the revision in writing. Unapproved drafts carry zero authority.

---

## Active Holds & Stop Orders (Effective Immediately)

> Record dated operational pauses, holds, or stop orders here so every new session sees them immediately without rewriting historical procedure text below.

- **Status:** `None active` *(or list dated Stop Order, exact restriction, and written resume condition)*

---

## Part 1 — Operating Procedures Baseline

### Document Control

| Field | Value |
| :--- | :--- |
| **Document ID** | `<PROC-01>` |
| **Version** | `v1.0` |
| **Effective Date** | `YYYY-MM-DD` |
| **Status** | `Active (Approved Baseline)` / `UNCONFIRMED DRAFT` |
| **Owner / Final Authority** | `<Human Owner Full Name>` |
| **Canonical Location** | `<Private governance folder or canonical path>` |

### 1. Roles, Authority & Unconditional Separation of Duties

| Role | Scope & Permitted Actions | Hard Boundaries |
| :--- | :--- | :--- |
| **Human Owner (Final Authority)** | Approves work orders, procedure changes, spending, external messages, public branch pushes/PR submissions, public merges, and production releases. | **Unconditional Non-Author Rule:** Can never independently review or approve any code change, release, procedure change, or emergency deviation they personally authored. Whenever the Human Owner personally authors a change, an eligible non-author human approver must approve it; if none is available, record that limitation and keep release or promotion on `HOLD`. |
| **Builder / Author (AI or Human)** | Implements scoped changes and runs verification in isolated non-production environments. | Can never review or approve own work; can never self-authorize an emergency deviation, public branch push, PR submission, merge, tag, or production deployment. |
| **Independent Reviewer (Distinct Non-Author)** | Evaluates diffs, raw logs, checksums, public hygiene, and impact studies; issues advisory review outcomes and stop-work holds. | Must have zero authoring participation in the candidate; can never authorize public push/PR submission, merge, procedure promotion, or production release. |

**Accountability Rules:**
- **Single Owner Rule:** Every work order or task has one accountable owner; secondary contributors are listed separately.
- **Consistent Identity:** Every contributor signs private work records with one consistent identifier (`Signed: <Role> | YYYY-MM-DD`) and never impersonates another contributor or the Human Owner.
- **Private Handoffs Only:** Handoffs carry only the work-order/task ID, exact locations, hashes, limits, and next actions—never secrets, credentials, or personal contact data—and stay out of public repositories.

### 2. Protected Assets & Stop-Work Authority

**Protected Assets (require explicit non-author Human Owner approval and dedicated review before modification):**
- `<e.g., Auth/security/policy enforcement modules, release signing config, CI workflows, production deployment targets, historical release tags>`

**Stop-Work Authority:** Any independent reviewer or lead contributor may halt active work immediately if a task exceeds approved scope, leaks secrets/private data, weakens a required check, or produces an unexplained checksum/identity mismatch.

### 3. Mandatory 5-Stage Change Lifecycle

1. **Claim & Verify Scope:** Read active procedures, holds, active deviations, logbook, and work order; confirm exact repo, branch, and environment.
2. **Pre-Flight Secret & Boundary Check:** Confirm no credentials, real user data, or unauthorized edits to protected assets.
3. **Execute Within Approved Scope:** Work only in the Verification Environment; record factual results honestly (`PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED`).
4. **Independent Verification & Separate Public Gates:** Hand a blind first-pass packet to a distinct non-author reviewer. For public repositories, keep **Pre-Push Public Hygiene Verification** (`06-public-publishing-checklist.md`), **Public Push / PR Authorization**, **Hosted Verification**, **Public Merge Authorization**, and **Final Release Sign-Off** strictly separate—none automatically authorizes another.
5. **Human Sign-Off, Handoff & Archive:** Obtain explicit written non-author Human Release Sign-Off (`03-human-release-signoff.md`) before production release; append signed entry to `04-project-logbook-and-handoff.md`.

### 4. Versioning Standard

| Version Format | Meaning | Enforcement Status |
| :--- | :--- | :--- |
| `v0.x` | Initial draft under preliminary design | Non-binding draft |
| `vX.Y-draft` | Proposed amendment to an active procedure awaiting study and approval | Non-binding draft (prior baseline remains active) |
| `vX.Y` *(minor)* | Clarifications, updated paths/examples, non-structural improvements | Active after non-author review + written human approval |
| `vX.0` *(major)* | Changes to authority, safety gates, scope, or workflow stages | Active after non-author review + written human approval |

### 5. Bounded Emergency Deviations

Emergency deviations are strictly bounded, documented variances for acute operational emergencies—never shortcuts around core governance.

- **Authorization Authority:**
  - **Explicit Prior Written Human Authorization Required:** No contributor may deviate from an active procedure without **explicit prior written authorization** from an eligible **non-author Human Owner / designated Human Approver** defining the permitted narrow scope, single responsible owner, start timestamp, and hard expiration timestamp.
  - **Defensive Containment Is Not a Deviation:** In an active security compromise, data-integrity threat, or runaway process, an incident responder may execute *protective stop-work / containment-only actions* immediately (for example: halting a runaway process, revoking a compromised credential, blocking outbound access, or taking a broken download offline) and must log the action and notify the Human Owner within **2 hours**. Protective containment never authorizes shipping code, pushing to public branches, opening PRs, merging, or bypassing any procedural control.
  - **No Self-Authorization:** AI assistants, builders, and authors may **never** self-authorize an emergency deviation to ship changes, open public PRs, merge code, relax verification checks, or alter scope.
- **Non-Waivable Safeguards (NEVER Bypassed Under Any Emergency Deviation):**
  1. **Unconditional Non-Author Approval:** No AI or human author may review or approve their own work, or authorize an emergency deviation to ship or promote their own work.
  2. **Independent Non-Author Review:** Never bypass independent non-author review of code changes, release candidates, or procedure changes.
  3. **Active Stop Orders & Holds:** An emergency deviation can **never** override, suspend, or weaken an active Stop Order or explicit Hold listed at the top of this procedure or in the project logbook.
  4. **Secret, Credential & Privacy Protection:** Zero exposure of credentials, secrets, personal data, or private records; `06-public-publishing-checklist.md` Stop-and-Report-Privately rules are never weakened or waived.
  5. **Human Release Authority, Mandatory Approval Conditions, Tested Rollback & Immutable History:** Public merges and production release each still require explicit written non-author human authorization. Production release also requires all seven Mandatory Production Approval Eligibility conditions and tested, independently verified rollback readiness (`RB-01 = PASS`). Production release sign-off (`03-human-release-signoff.md`), honest recording of all check states (`PASS` / `FAIL` / `NOT RUN` / `NOT VERIFIED`), zero weakening or deletion of tests, and zero deletion or overwriting of prior `HOLD` decisions, logbook entries, historical signatures, or published release tags remain mandatory.
- **Hard Expiration, Auto-Termination & Non-Permanence:**
  - Every emergency deviation carries an explicit start timestamp and hard expiration timestamp of **at most 7 calendar days** (shorter whenever practical) with **no silent renewal**.
  - **What Happens Upon Expiration:** At the hard expiration timestamp, the deviation **automatically terminates** and control immediately reverts to the confirmed baseline procedure with **zero grace period**. Any continued reliance on the varied practice after expiration is an unauthorized policy violation requiring immediate stop-work until either (a) closed with documented restoration evidence proving full return to baseline, or (b) formally approved and promoted through the full Part 2 Change Request + 4-Vector Impact Study + Independent Non-Author Review + Written Non-Author Human Approval workflow.
  - A deviation never amends the baseline procedure or sets precedent.

**Required Emergency Deviation Record (Log Immediately in `04-project-logbook-and-handoff.md`):**
```markdown
- **Deviation ID:** `DEV-NNN`
- **Authorizing Human (Eligible Non-Author) & Approval Timestamp:** `<Full Name> | YYYY-MM-DD HH:MM TZ`
- **Responsible Owner (Single):** `<Single accountable owner executing the bounded variance>`
- **Incident Trigger:** `<Exact acute outage, security event, or integrity threat>`
- **Permitted Narrow Scope & Clause Varied:** `<Single specific procedural clause temporarily varied; never a blanket waiver>`
- **Compensating Controls:** `<Active containment/mitigation controls during variance>`
- **Non-Waivable Safeguards Confirmed Intact:** `YES` (unconditional non-author approval, independent review, active Stop Orders/Holds, secret/privacy protection, human release authority & all 7 approval conditions, tested rollback `RB-01`, honest evidence, immutable history)
- **Start Timestamp (Beginning):** `YYYY-MM-DD HH:MM TZ`
- **Hard Expiration Timestamp (<= 7 calendar days; auto-terminates with zero grace period):** `YYYY-MM-DD HH:MM TZ`
- **Restoration Steps & Required Post-Incident Evidence:** `<Exact steps and logs proving return to baseline at or before expiration>`
```

### 6. Version History

| Version | Date | Author | Summary of Change | Approval Status |
| :--- | :--- | :--- | :--- | :--- |
| `v1.0` | `YYYY-MM-DD` | `<Author>` | Initial operating procedures baseline. | `Approved by <Non-Author Human Approver>` |

---

## Part 2 — Procedure Change Request (CR) & Impact Study

*(Copy this section into a separate private file—e.g., `CR-001-<short-title>.md`—whenever proposing a change to an active procedure. The prior confirmed version stays binding until non-author review, written non-author human approval, and promotion.)*

### Change Request Header

| Field | Value |
| :--- | :--- |
| **Change Request ID** | `<CR-ID>` |
| **Status** | `UNCONFIRMED DRAFT` / `IN REVIEW` / `HOLD` / `APPROVED & PROMOTED` / `WITHDRAWN` |
| **Target Document & Current Version** | `<PROC-01 vX.Y>` |
| **Proposed Version** | `<vX.Y+1-draft (minor) / vX+1.0-draft (major)>` |
| **Requesting Author** | `<Author Name or Role>` |
| **Independent Reviewer (Non-Author)** | `<Distinct Non-Author Name or Role>` |
| **Human Approver (Non-Author)** | `<Eligible Non-Author Human Approver Full Name>` |

- **Target Sections / Clauses:** `<Exact sections to amend>`
- **Operational Rationale / Trigger:** `<Concrete defect, friction, or incident prompting this change>`
- **Exact Proposed Redline / Wording:** `<State exact additions, replacements, or deletions>`

### Mandatory 4-Vector Impact Study

1. **Affected Roles, Tools & Workflows:** `<List every workflow, contributor role, repository, or template affected>`
2. **Risk & Safety Gate Impact:** `<Explicitly verify whether any approval gate, unconditional non-author separation, rollback rule, public-gate separation, or secret/privacy control is weakened>`
3. **Cross-Document Conflicts:** `<Identify companion templates, startup prompts, checklists, or active work orders that require harmonization>`
4. **Rollback Plan:** `<Exact prior confirmed revision/commit/file hash to restore if the change causes friction or regressions; never relax secret-handling or non-waivable safeguards during rollback>`

### Independent Non-Author Review
- **Impact Study Outcome:** `PASS` / `CHANGES REQUIRED`
- **Proposed Wording Outcome:** `PASS` / `CHANGES REQUIRED`
- **Findings / Required Fixes:** `<None, or numbered list>`

`Signed: <Independent Reviewer Name or Role> | YYYY-MM-DD`

### Human Approver Decision & Promotion Record

> **Mandatory Procedure Promotion Eligibility Rule:** `APPROVE FOR PROMOTION` is permitted **ONLY** when ALL four conditions are met:
> 1. `Impact Study Outcome` = `PASS` (independently reviewed by a distinct non-author).
> 2. `Proposed Wording Outcome` = `PASS` (independently reviewed by a distinct non-author).
> 3. Zero unresolved findings or required fixes (if the independent reviewer records `CHANGES REQUIRED` on either the impact study or proposed wording, or if review is missing, promotion is **prohibited**—status must remain `HOLD` or `UNCONFIRMED DRAFT`).
> 4. An eligible **non-author Human Approver** signs in writing (unconditional: if the Human Owner authored the CR and no eligible non-author human approver is available, record that limitation and keep promotion on `HOLD`).

- **Eligibility Confirmation (All Must Hold for `APPROVE FOR PROMOTION`):**
  - **Impact Study Outcome = `PASS`:** `YES` / `NO`
  - **Proposed Wording Outcome = `PASS`:** `YES` / `NO`
  - **Unresolved Review Findings:** `NONE` / `<List — blocks promotion>`
- **Decision:** `APPROVE FOR PROMOTION` / `HOLD` / `REJECT` / `WITHDRAW`
- **Promoted Version & Effective Date:** `<vX.Y — YYYY-MM-DD, or "Not promoted">`
- **Prior Baseline Archived At:** `<Path / Git commit / Revision ref>`
- **Startup Docs / Logbook Updated:** `YES` / `NO`

`Signed: <Eligible Non-Author Human Approver Full Name> | YYYY-MM-DD`
