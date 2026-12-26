# Project Logbook & Handoff Ledger: <Project Name>

> **Append-Only Rule:** Never delete, rewrite, or silently alter prior entries or historical signatures. If an earlier record becomes outdated or contains an error, add a new dated entry correcting or superseding it. Keep this logbook in a **private** location; never copy internal logbook entries or agent signatures into public commits, PRs, or release notes.

## Document Control

| Field | Value |
| :--- | :--- |
| **Project** | `<Project Name>` |
| **Canonical Location** | `<Private path or private doc location>` |
| **Operating Procedures Baseline** | `<PROC-01 vX.Y>` |
| **Human Final Authority** | `<Human Maintainer Full Name>` |
| **Last Updated** | `YYYY-MM-DD` |

**What to Log vs. Skip:**
- **Log:** Work-order openings/closures, design and scope decisions, code/configuration/dependency changes, test and review receipts, separate public-gate authorizations (hygiene check, PR push, hosted CI, merge, release), procedure changes, bounded emergency deviations (`DEV-NNN`), incidents, and cross-session handoffs.
- **Skip:** General brainstorming, casual research, or routine non-technical copywriting unless it results in a software, configuration, procedure, or release change (in which case log the resulting change and evidence).

---

## Current Project Snapshot & Active Holds (Read First Every Session)

- **Active Accepted Baseline:** `<e.g., v1.4.2 — commit 40-char SHA, artifact SHA-256>`
- **Current Release / Work State:** `<1–2 sentences summarizing what is accepted, what is in progress, and what is held>`
- **Active Holds & Hard Limits:**
  - `<e.g., Production release HELD pending T-04 and RB-01 on isolated test VM>`
  - `<e.g., Spending limit: $0 without explicit written human approval>`
  - `<e.g., Public push/PR, merge, and release each require separate written human authorization>`
- **Active Bounded Emergency Deviations:** `None active` *(or list `DEV-NNN`, authorizing non-author human, narrow clause varied, and hard expiration timestamp <= 7 calendar days)*

---

## Active Work Orders & Candidate Board

Keep this table up to date so any contributor opening a fresh chat immediately sees who owns what, what is verified vs. builder-reported, and what waits on the human maintainer.

| ID | Scope / Candidate | Owner | Independent Reviewer | Exact Ref (Commit / Hash) | Current Status | Next Gate | Waiting On |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<WO-ID>` | `<Short title / CAND-01>` | `<Single Owner>` | `<Non-Author Reviewer>` | `<40-char SHA or artifact ref>` | `<e.g., HOLD — Code Review PASS; Hygiene PASS; T-04 & RB-01 NOT RUN>` | `<Exact next verification or decision>` | `<Role or Human>` |

---

## Pending Human Decisions & Open Gaps

- **Decisions Waiting on Human Approver:**
  - `<Decision ID>: <Concise question and options, or "None">`
- **Known Gaps / Unverified Risks:**
  - `<Gap ID>: <What remains unverified or blocked, or "None">`

---

## Append-Only Session & Handoff Log (Newest First)

### Quick Index Table

| Date | Entry ID | Contributor | Work Order / Candidate | Prepared / Changed | Independently Verified vs. Pending | Receipt Status | Signature |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `YYYY-MM-DD` | `LOG-002` | `<Role>` | `<WO-ID / CAND-01>` | `<Short factual summary>` | `<Verified: ... \| Pending: ...>` | `CONFIRMED / PENDING` | `Signed: <Role> \| YYYY-MM-DD` |
| `YYYY-MM-DD` | `LOG-001` | `<Role>` | `<WO-ID>` | `<Short factual summary>` | `<Verified: ... \| Pending: ...>` | `CONFIRMED` | `Signed: <Role> \| YYYY-MM-DD` |

---

### Detailed Handoff Entry Template (Copy & Append for Each Significant Session)

```markdown
### <LOG-ID> | YYYY-MM-DD | <WO-ID / Short Title> (<Contributor Role>)

- **Prepared / Changed (Builder-Reported or Authored):**
  - <Exact files, patches, builds, or documents created/updated>
- **Independently Verified (with Basis):**
  - <Items directly reproduced or verified from raw logs/checksums, or "None — awaiting non-author review">
- **Pending / Not Run / Blocked:**
  - <Every open test, environment block, or unresolved finding>
- **Deliverable Location & Readback Verification:**
  - **Location:** `<Exact private path, branch, or authorized shared folder (never session-only links)>`
  - **Artifact / Patch SHA-256 (64-char):** `<64-char SHA-256 or "N/A — docs only">`
  - **Readback Check:** `PASS` (re-read saved copy and confirmed hash match) / `NOT APPLICABLE`
- **Active Limits & Holds Preserved:**
  - <Confirm no unauthorized push, PR, merge, tag, deployment, or spend occurred>
- **Handoff Target & Next Concrete Action:**
  - **To:** `<Next Role / Non-Author Reviewer / Human Approver>`
  - **Next Action:** `<Single concrete next step>`
  - **Blind Review Packet Note (if handing off for review):** `<Confirm Part B narrative summary and suggested verdict withheld until reviewer records initial assessment>`
  - **Receipt Status:** `PENDING` *(update via append-only reply or status row to `CONFIRMED` once recipient verifies access)*

Signed: <Contributor Role> | YYYY-MM-DD
```
