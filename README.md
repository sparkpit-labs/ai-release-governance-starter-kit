# AI Release Governance Starter Kit

A minimal, tool-agnostic Markdown kit for maintainers and small teams using AI coding assistants. It works in any ordinary text editor—including offline—with zero installation, scripts, automation, accounts, or paid services.

Designed to help a maintainer or reviewer answer six release questions quickly—and keep multi-session, multi-agent work traceable without leaking private governance records into public repositories:

1. What work was authorized?
2. Who performed it?
3. Who independently checked it (and on what evidence basis)?
4. What was tested and what remains untested?
5. Which exact candidate did the human approve or hold?
6. How can the previous working version be restored?

---

## Progressive Adoption (Start Small, Grow Only If Needed)

Adopt only the level your workflow actually needs:

| Level | When to Use It | Templates Included |
| :--- | :--- | :--- |
| **Level 1 — Core Release Gate** *(Start here)* | Any single-change or solo AI-assisted release needing clear authorization, independent review, and tested rollback. | [01-work-order.md](templates/01-work-order.md), [02-independent-review.md](templates/02-independent-review.md), [03-human-release-signoff.md](templates/03-human-release-signoff.md) |
| **Level 2 — Multi-Session & Multi-Agent Continuity** | Projects spanning multiple chat sessions, context resets, multiple AI tools, or evolving team rules. | [00-ai-session-startup.md](templates/00-ai-session-startup.md), [04-project-logbook-and-handoff.md](templates/04-project-logbook-and-handoff.md), [05-operating-procedures-and-change-control.md](templates/05-operating-procedures-and-change-control.md) |
| **Level 3 — Public Repo & Open-Source Hygiene** | Shipping AI-assisted work to public repositories, public release downloads, or public docs sites. | [06-public-publishing-checklist.md](templates/06-public-publishing-checklist.md) |

---

## Start Here (Quick Start — Level 1 Core Release Gate)

1. Copy the three core templates into a **private** folder for your change:
   - [01-work-order.md](templates/01-work-order.md)
   - [02-independent-review.md](templates/02-independent-review.md)
   - [03-human-release-signoff.md](templates/03-human-release-signoff.md)
2. Complete the **Work Order** before implementation. Name one owner, assign a distinct non-author reviewer, define boundaries, and list required checks (including rollback verification `RB-01`).
3. Have the author record the **exact candidate** (full 40-char commit SHA, exact artifact filename, complete 64-char SHA-256, build reference), factual test and rollback results, known gaps, and boundary confirmation in **Part A** of the Author Handoff.
4. Give a **separate independent reviewer** a private review copy of the approved work order (through **Part A**), exact base and candidate identifiers, diff, and redacted original evidence. Include all check results, missing checks, known risks, rollback test status (`RB-01`), and the boundary confirmation—even if a fact is recorded in a separate file. Keep the signed original intact. Hold back **Part B** (the author's narrative summary), any suggested verdict, and earlier review conclusions until the reviewer records an initial assessment.
5. For public repositories, keep **Pre-Push Public Hygiene Verification** ([06-public-publishing-checklist.md](templates/06-public-publishing-checklist.md)), **Push / PR Authorization**, **Hosted Verification**, **Merge Authorization**, and **Final Release Sign-Off** strictly separate—none automatically authorizes another.
6. Have an **eligible non-author human approver** verify all mandatory approval conditions, confirm tested rollback readiness (`RB-01`), and record `APPROVE`, `HOLD`, or `REJECT`.

**A successful build, passing public hygiene check, passing hosted CI run, or passing code review never authorizes pushing, merging, or releasing. Any missing check, failed check, builder-reported-only unverified check, non-PASS code review, untested or failed rollback, or unresolved release blocker keeps the release on `HOLD` or `REJECT`.**

If the artifact changes, create a new candidate record and reassess its evidence.

See the complete fictional worked example—a synthetic desktop app release held on missing upgrade and rollback tests, plus matching multi-session logbook, procedure change request, and non-circular public hygiene checklist—in [examples/spl-cinderleaf-v1.5.0/](examples/spl-cinderleaf-v1.5.0/03-human-release-signoff.md):
- [Example 01 — Work Order](examples/spl-cinderleaf-v1.5.0/01-work-order.md)
- [Example 02 — Independent Review](examples/spl-cinderleaf-v1.5.0/02-independent-review.md)
- [Example 03 — Human Release Sign-Off (HOLD)](examples/spl-cinderleaf-v1.5.0/03-human-release-signoff.md)
- [Example 04 — Project Logbook & Handoff Ledger](examples/spl-cinderleaf-v1.5.0/04-project-logbook.md)
- [Example 05 — Procedure Change Request & Impact Study](examples/spl-cinderleaf-v1.5.0/05-procedure-change-request.md)
- [Example 06 — Public Publishing & Privacy Hygiene Checklist](examples/spl-cinderleaf-v1.5.0/06-public-publishing-checklist.md)

---

## Release & Governance Flow

```text
[0. Fresh Session Startup (Level 2 — 00-ai-session-startup.md)]
   Read active procedures (05), holds/stop orders, active deviations, logbook (04), and work order (01)
   Never assume an earlier chat is current
          |
          v
[1. Human Maintainer]
   Writes & approves 01-work-order.md (single owner, reviewer, scope, T-01..T-N + RB-01, stop rules)
          |
          v
[2. Author (AI or Human) — Verification Environment Only]
   Builds candidate, records 40-char commit + filename + 64-char SHA-256,
   logs PASS / FAIL / NOT RUN / NOT VERIFIED, completes Part A (factual status/gaps/rollback)
   & Part B (narrative held back); logs verified readback hash in 04-project-logbook
          |
          +-- Gate: Author can never independently review or approve own work (unconditional)
          v
[3. Independent Reviewer (Distinct Non-Author)]
   Receives blind first-pass packet (WO through Part A + diff + redacted raw logs; Part B withheld)
   Records Verification Basis + What Could Not Be Verified + Code Review + Required Verification
   in 02-independent-review.md (and Gate 1 Public Hygiene Verification in 06 if public)
          |
          +-- Gate (Public Repos Only — Separate Non-Circular Gates):
          |      Gate 1: Pre-Push Public Hygiene (06) = PASS (advisory only)
          |      Gate 2: Human authorizes Push / PR Submission (allows hosted CI; never merge/release)
          |      Gate 3: Hosted / Post-PR Verification inspected by non-author reviewer
          |      Gate 4: Eligible non-author human authorizes Merge (distinct from tagging/distribution)
          v
[4. Eligible Non-Author Human Approver — Final Release Sign-Off (Gate 5)]
   Checks all 7 Mandatory Approval Conditions + tested rollback (RB-01) in 03-human-release-signoff.md
   Records explicit APPROVE, HOLD, or REJECT and logs outcome in 04-project-logbook
          |
          +--> HOLD (only outstanding issues are missing verification; identical bytes & existing Code Review PASS):
          |      Run test -> Independent Reviewer signs Append-Only Addendum
          |      -> Eligible Human appends decision meeting all 7 conditions (original HOLD preserved)
          |
          +--> Artifact hash or source commit changes:
          |      Create new candidate-02/ directory -> New review + sign-off
          |
          +--> APPROVE (all 7 conditions met, non-author human-signed, RB-01 PASS, public hygiene PASS if public):
                 Publish exact approved candidate to Intended Deployment Environment (Production)
```

---

## Where Records Live

Keep completed governance records in a **private, versioned directory** by default—physically separated from public source files, with one folder per candidate so earlier `HOLD` decisions are never overwritten:

```text
private-governance/
├── 00-ai-session-startup.md
├── 04-project-logbook.md
├── 05-operating-procedures.md
├── change-requests/
│   └── CR-001-blind-review-split.md
└── release-records/
    └── v1.5.0/
        ├── candidate-01/
        │   ├── 01-work-order.md
        │   ├── 02-independent-review.md
        │   ├── 03-human-release-signoff.md
        │   └── 06-public-publishing-checklist.md
        └── candidate-02/
            ├── 01-work-order.md
            ├── 02-independent-review.md
            ├── 03-human-release-signoff.md
            └── 06-public-publishing-checklist.md
```

Maintainers may instead store records in a private documentation repository, private shared workspace, or internal tracker when visibility and retention fit the project. Keep sensitive logs, credentials, internal agent handoff signatures, local paths, and restricted evidence outside public repositories; reference them without copying confidential contents into public records.

---

## When to Use vs. Skip

**Use the full release kit (Level 1 + applicable Level 2/3) for:**
- Any production release or public repository promotion.
- User-visible behavior changes.
- Installation, packaging, or upgrade changes.
- Authentication, permissions, security, or data-handling changes.
- Dependency or configuration changes affecting runtime behavior.
- AI-assisted changes with meaningful operational consequences.

**Skip the full release kit (and routine work logging) for:** a spelling correction, formatting cleanup, explanatory comment, or casual brainstorming/research that changes no behavior, instructions, permissions, release content, procedures, or operational outcome. If research or planning later triggers a software, config, or procedure change, log the resulting change and its supporting evidence.

**When uncertain, use the kit.**

---

## Independent Reviewer Context, Evidence Provenance & Unconditional Non-Author Boundary

**Blind First-Pass Review Packet:** Keep the author's signed original work order intact and hand the independent reviewer a separate private review copy containing:
1. The approved work order and acceptance criteria (including **Part A** of the Author Handoff: factual check results, missing checks, known risks, rollback test status `RB-01`, and boundary confirmation).
2. The exact base and candidate identifiers (40-char commits, artifact filenames, 64-char SHA-256s), Verification Environment, Intended Deployment Environment, and relevant diff.
3. Redacted original build logs, test results, and supporting evidence.

Hold back **Part B** (the author's narrative summary), any suggested verdict, and earlier review conclusions until the reviewer records an initial assessment.

**Verification Basis Honesty:** Reviewers must explicitly distinguish what they independently verified from what was only reported by the builder using four explicit values in `02-independent-review.md`:
- `Independently Reproduced` — Reviewer directly inspected the diff/artifact or ran the check themselves.
- `Raw Log Inspected` — Reviewer inspected complete, original redacted build/test logs and checksums.
- `Builder-Reported Only` — Count or claim stated by the author without raw evidence inspected by the reviewer (does **not** satisfy independent verification for production approval).
- `Not Verified` — Check was not run or no verifiable evidence exists.

Reviewers must also state explicitly **what could not be verified** (e.g., an unavailable OS target, unrun hosted CI, or untested live runtime path).

**Unconditional Non-Author Boundary:** Use a **distinct non-author**. A fresh chat session alone does not establish independence if it shares the author's role, history, or involvement in producing the work. If independent review is unavailable, record that limitation and keep production release on `HOLD`.

In the standard AI-assisted workflow, an AI assistant authors the change, a distinct non-author reviews it, and the solo human maintainer (non-author) makes the release decision. If a solo human maintainer **personally authors the change**, non-author separation applies unconditionally: an author can never independently approve their own code change, release, procedure revision, or emergency deviation. Obtain an eligible independent human approver (and independent reviewer); if none is available, record that limitation and keep release or promotion on `HOLD`.

---

## Separate Status Model & Mandatory Production Approval Rule

Keep these decisions visibly separate—never collapse them into one hybrid label or create circular approval gates:

| Decision / Gate | Permitted Values | Decided By |
| :--- | :--- | :--- |
| **Code Review** | `PASS` / `CHANGES REQUIRED` / `INSUFFICIENT EVIDENCE` | Independent Reviewer |
| **Required Verification** | `COMPLETE` / `INCOMPLETE` / `FAILED` | Independent Reviewer |
| **Public Hygiene Verification (`06`, if public)** | `PASS` / `FAIL` / `INCOMPLETE` *(never authorizes push, PR, merge, or release)* | Contributor + Independent Reviewer |
| **Public Push / PR Authorization (if public)** | `AUTHORIZED` / `HELD` / `NOT APPLICABLE` *(allows opening PR / running hosted CI only)* | Human Owner |
| **Hosted / Post-PR Verification (if PR opened)** | `PASS` / `FAIL` / `NOT RUN` / `NOT APPLICABLE` *(never authorizes merge or release)* | Independent Reviewer |
| **Public Merge Authorization (if public)** | `AUTHORIZED` / `HELD` / `REJECTED` / `NOT APPLICABLE` *(distinct from tagging/distribution)* | Eligible Non-Author Human Only |
| **Production Release (`03`)** | `APPROVE` / `HOLD` / `REJECT` *(blank, contradictory, or incomplete = `HOLD`)* | Eligible Non-Author Human Only |

Every individual check in a work order or review uses one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`.

**Mandatory Production Approval Eligibility Rule (applies to both initial and subsequent human decisions):** `APPROVE` is permitted **only** when ALL seven conditions are met:
1. `Code Review` = `PASS`.
2. `Required Verification` = `COMPLETE` (builder-reported-only counts without independent evidence inspection do not satisfy this condition).
3. Every required check (`T-01`–`T-N`) = `PASS`.
4. Zero unresolved release blockers (and for public repositories or downloads, **Public Hygiene Verification** in [06-public-publishing-checklist.md](templates/06-public-publishing-checklist.md) = `PASS` for the exact outgoing candidate and metadata).
5. Confirmed exact candidate identity (40-char commit SHA, filename, 64-char SHA-256, build reference).
6. Tested rollback readiness (`RB-01`): rollback must be tested and independently verified before release approval, with the rollback target identity, triggers, recovery steps, test result (`PASS`), and evidence recorded (`FAIL`, `NOT RUN`, or `NOT VERIFIED` means `HOLD`).
7. Independent non-author review completed and eligible non-author human approver signs.

Otherwise, `APPROVE` is unavailable—the decision must remain `HOLD` or `REJECT` as appropriate.

---

## Candidate Replacement & Rebuild Rules

| Change After Review | Required Action |
| :--- | :--- |
| **Missing test completed against identical candidate bytes** (same 40-char commit SHA and same 64-char SHA-256) **with existing `Code Review = PASS` and no outstanding issue other than missing verification** | Have the independent reviewer verify the new evidence, carry forward the actual prior code review outcome (never auto-promoting `CHANGES REQUIRED` or `INSUFFICIENT EVIDENCE`), and sign the **Append-Only Evidence Addendum** in `02-independent-review.md`. Then obtain a fresh human decision meeting all seven approval conditions while preserving the original `HOLD`. |
| **Same version, same commit, different installer/artifact SHA-256** (same-version rebuild) | **Do not use the unchanged-candidate addendum.** Create a **new candidate record** (`candidate-02/`). Repeat build verification, artifact checks, and all applicable installer, upgrade, smoke, and rollback/recovery verification checks (`RB-01`)—recorded in `candidate-02/01-work-order.md`, reconciled in `candidate-02/02-independent-review.md`, and confirmed in `candidate-02/03-human-release-signoff.md`—obtain an **artifact-focused independent review**, and issue a fresh human decision. |
| **Source commit changes** (new 40-char commit SHA) | Create a new candidate record and repeat required verification and independent review for the new commit. |
| **Packaging, signing, or dependency inputs change** | Create a new candidate record, reassess affected inputs, and repeat artifact-dependent and affected source checks. |
| **Artifact identity cannot be established** | `HOLD`. Obtain complete, verifiable candidate evidence before continuing. |
| **Identical bytes and unchanged inputs** | Existing applicable evidence may be referenced after confirming exact identity. |

For a same-commit rebuild, source-only test evidence may be carried forward **only** when relevant source, dependency, and test inputs are confirmed unchanged and the independent reviewer records that justification in the new candidate's review. If the impact cannot be established, repeat the complete required test set.

**Gate 4 Merge-Commit Identity Rule:** When Gate 4 merges an approved PR via a standard PR merge commit that preserves the exact reviewed candidate commit as parent and produces an **identical Git tree SHA** with zero file or artifact byte changes, record both the reviewed commit SHA and the merge commit SHA (verifying identical tree SHA and approved merge-commit metadata) without needing a code re-review. If Gate 4 alters the Git tree SHA, changes any file or artifact SHA-256, or uses a squash or rebase that does not preserve the reviewed commit identity (even if the Git tree SHA is identical), treat the result as a **new candidate** (`candidate-02/`) and verify/re-review before Gate 5.

**A different SHA-256 always invalidates the previous artifact authorization.** Never overwrite an earlier candidate's decision, and never move or delete historical release tags during rollback.

---

## Multi-Session Continuity, Procedure Changes & Public Publishing (Levels 2 & 3)

- **AI Session Startup ([00-ai-session-startup.md](templates/00-ai-session-startup.md)):** Drop the compact rule block into `AGENTS.md`, assistant instruction files, or fresh chats so assistants read current procedures, active holds, active deviations, logbooks, and work orders before touching files, verify deliverables by readback + SHA-256, and never self-approve.
- **Project Logbook & Handoffs ([04-project-logbook-and-handoff.md](templates/04-project-logbook-and-handoff.md)):** Maintain an append-only history across chats and tools, keep a live snapshot of active holds, deviations, and work orders at the top, distinguish prepared vs. verified vs. pending items, and confirm handoff receipt.
- **Operating Procedures & Change Control ([05-operating-procedures-and-change-control.md](templates/05-operating-procedures-and-change-control.md)):** Govern changes to the rules themselves with an Active Holds / Stop Orders banner, unconditional non-author approval, a 4-vector Impact Study requiring independent `PASS` on both study and wording before promotion, semantic versioning, and bounded emergency deviations requiring explicit prior written non-author human authorization (max 7 calendar days, auto-terminating with zero grace period, and never waiving non-author approval, independent review, active Stop Orders/Holds, secret/privacy controls, human release authority, the seven Mandatory Production Approval Eligibility conditions, tested rollback `RB-01`, or immutable history).
- **Public Publishing & Privacy Hygiene ([06-public-publishing-checklist.md](templates/06-public-publishing-checklist.md)):** Audit commit author/committer identities, tests/fixtures/generated files, private-to-public boundaries, and Stop-and-Report-Privately rules under a fail-closed check model (`PASS` / `FAIL` / `INCOMPLETE` / justified `N/A`) while keeping five public gates strictly separate: Pre-Push Hygiene Verification, Push / PR Authorization, Hosted Verification, Merge Authorization, and Final Release Sign-Off.

---

## What This Kit Intentionally Leaves Out

To stay lightweight and portable for solo maintainers and small teams, this kit omits CI policy bots, YAML/JSON schemas, custom CLIs, cryptographic attestations/SBOM pipelines, enterprise RBAC or compliance mappings, runtime sandboxes, and external tracker integrations. Add automation only after the plain-Markdown habit proves itself in real releases.

---

## Contributing, Changelog & Notices

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose template or example improvements.
- **Changelog:** See [CHANGELOG.md](CHANGELOG.md) for version history.
- **Attribution:** Prepared by the Spark Pit Labs Team.
- **Fictional Example & Testing Scope:** The `examples/spl-cinderleaf-v1.5.0/` records are a 100% synthetic illustration—no real application, installer, production deployment, or timed human usability study of this kit or its examples is represented.
- **No Legal or Compliance Warranty:** These plain-Markdown templates are lightweight engineering workflow aids provided as-is; they are not legal, regulatory, or security compliance advice.
- **License:** [MIT](LICENSE) applies to the starter kit files in this repository only.
