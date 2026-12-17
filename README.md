# AI Engineering Governance Starter Kit

A minimal, tool-agnostic Markdown kit for solo maintainers using AI coding assistants. It works in any ordinary text editor—including offline—with zero installation, scripts, automation, accounts, or paid services.

Designed to help a maintainer or reviewer answer six release questions quickly:
1. What work was authorized?
2. Who performed it?
3. Who independently checked it?
4. What was tested and what remains untested?
5. Which exact candidate did the human approve or hold?
6. How can the previous working version be restored?

---

## Start Here (Quick Start)

1. Copy the three templates into a private folder for your change:
   - [01-work-order.md](templates/01-work-order.md)
   - [02-independent-review.md](templates/02-independent-review.md)
   - [03-human-release-signoff.md](templates/03-human-release-signoff.md)
2. Complete the **Work Order** before implementation. Name one owner, define boundaries, and list required checks.
3. Have the author record the **exact candidate** (full 40-char commit SHA, exact artifact filename, complete 64-char SHA-256, build reference), test results, and any missing evidence.
4. Give a **separate independent reviewer** the work order, exact candidate identifiers, diff, and original evidence.
5. Have an **eligible non-author human approver** verify all mandatory approval conditions, confirm rollback readiness, and record `APPROVE`, `HOLD`, or `REJECT`.

**A successful build does not authorize release. A successful review does not authorize release. Any missing check, failed check, non-PASS code review, untested or failed rollback, or unresolved release blocker keeps the release on `HOLD` or `REJECT`.**

If the artifact changes, create a new candidate record and reassess its evidence.

See the complete fictional worked example—a synthetic desktop app release held on missing upgrade and rollback tests—in [examples/spl-cinderleaf-v1.5.0/](examples/spl-cinderleaf-v1.5.0/03-human-release-signoff.md):
- [Example 01 — Work Order](examples/spl-cinderleaf-v1.5.0/01-work-order.md)
- [Example 02 — Independent Review](examples/spl-cinderleaf-v1.5.0/02-independent-review.md)
- [Example 03 — Human Release Sign-Off (HOLD)](examples/spl-cinderleaf-v1.5.0/03-human-release-signoff.md)

---

## Release Flow

```text
[1. Human Maintainer]
   Writes 01-work-order.md (one owner, scope, required tests, stop rules)
          |
          v
[2. Author (AI or Human) — Verification Environment Only]
   Builds candidate, records 40-char commit + filename + 64-char SHA-256,
   logs PASS / FAIL / NOT RUN / NOT VERIFIED, signs Author Handoff
          |
          +-- Gate: Author cannot independently review or approve own work
          v
[3. Independent Reviewer (Distinct Non-Author)]
   Inspects work order, raw diff, and original build/test logs
   Records Code Review + Required Verification in 02-independent-review.md
          |
          +-- Gate: Independent review never authorizes production release
          v
[4. Eligible Non-Author Human Approver — Release Decision]
   Checks all 7 Mandatory Approval Conditions + tested rollback in 03-human-release-signoff.md
   Records explicit APPROVE, HOLD, or REJECT
          |
          +--> HOLD (only outstanding issues are missing verification; identical bytes & existing Code Review PASS):
          |      Run test -> Independent Reviewer signs Append-Only Addendum
          |      -> Eligible Human appends decision meeting all 7 conditions (original HOLD preserved)
          |
          +--> Artifact hash or source commit changes:
          |      Create new candidate-02/ directory -> New review + sign-off
          |
          +--> APPROVE (all 7 conditions met, non-author human-signed, rollback test PASS):
                 Publish exact approved candidate to Intended Deployment Environment (Production)
```

---

## Where Records Live

Keep completed records in a **private, versioned directory** by default—one folder per candidate so earlier `HOLD` decisions are never overwritten:

```text
release-records/
└── v1.5.0/
    ├── candidate-01/
    │   ├── 01-work-order.md
    │   ├── 02-independent-review.md
    │   └── 03-human-release-signoff.md
    └── candidate-02/
        ├── 01-work-order.md
        ├── 02-independent-review.md
        └── 03-human-release-signoff.md
```

Maintainers may instead store records in an appropriate repository documentation folder, issue, pull request, or unpublished release draft when visibility and retention fit the project. Keep sensitive logs, credentials, and restricted evidence outside public repositories; reference them without copying confidential contents into public records.

---

## When to Use vs. Skip

**Use the kit for:**
- Any production release.
- User-visible behavior changes.
- Installation, packaging, or upgrade changes.
- Authentication, permissions, or data-handling changes.
- Dependency or configuration changes affecting runtime behavior.
- AI-assisted changes with meaningful operational consequences.

**Skip the full kit for:** a spelling correction, formatting cleanup, or explanatory comment that changes no behavior, instructions, permissions, release content, or operational outcome.

**When uncertain, use the kit.**

---

## Independent Reviewer Context & Solo Human Author Boundary

Give the independent reviewer:
1. The approved work order and acceptance criteria.
2. The exact base and candidate identifiers (40-char commits, artifact filenames, 64-char SHA-256s), Verification Environment, Intended Deployment Environment, and relevant diff.
3. Redacted original build logs, test results, and supporting evidence.

Withhold the author's persuasive summary, suggested verdict, and earlier review conclusions until the reviewer records an initial assessment.

Use a **distinct non-author**. A fresh chat session alone does not establish independence if it shares the author's role, history, or involvement in producing the work. If independent review is unavailable, record that limitation and keep production release on `HOLD`.

**Solo Human Author Boundary:** In the standard AI-assisted workflow, an AI assistant authors the change, a distinct non-author reviews it, and the solo human maintainer (non-author) makes the release decision. If a solo human maintainer **personally authors the change**, strict separation still applies: an author cannot independently approve their own contribution. Obtain an eligible independent human approver (and independent reviewer); if no independent human approver is available, record that limitation and keep release on `HOLD`.

---

## Separate Status Model & Mandatory Production Approval Rule

Keep these three decisions visibly separate—never collapse them into one hybrid label:

| Decision | Permitted Values | Decided By |
| :--- | :--- | :--- |
| **Code Review** | `PASS` / `CHANGES REQUIRED` / `INSUFFICIENT EVIDENCE` | Independent Reviewer |
| **Required Verification** | `COMPLETE` / `INCOMPLETE` / `FAILED` | Independent Reviewer |
| **Production Release** | `APPROVE` / `HOLD` / `REJECT` *(blank, contradictory, or incomplete = `HOLD`)* | Eligible Non-Author Human Only |

Every individual check in a work order or review uses one explicit state: `PASS`, `FAIL`, `NOT RUN`, or `NOT VERIFIED`.

**Mandatory Production Approval Eligibility Rule (applies to both initial and subsequent human decisions):** `APPROVE` is permitted **only** when ALL seven conditions are met:
1. `Code Review` = `PASS`.
2. `Required Verification` = `COMPLETE`.
3. Every required check (`T-01`–`T-N`) = `PASS`.
4. Zero unresolved release blockers.
5. Confirmed exact candidate identity (40-char commit SHA, filename, 64-char SHA-256, build reference).
6. Tested rollback readiness: rollback must be tested before release approval, with the rollback target identity, triggers, recovery steps, test result (`PASS`), and evidence recorded (`NOT RUN` or `FAIL` means `HOLD`).
7. Independent non-author review completed and eligible non-author human approver signs.

Otherwise, `APPROVE` is unavailable—the decision must remain `HOLD` or `REJECT` as appropriate.

---

## Candidate Replacement & Rebuild Rules

| Change After Review | Required Action |
| :--- | :--- |
| **Missing test completed against identical candidate bytes** (same 40-char commit SHA and same 64-char SHA-256) **with existing `Code Review = PASS` and no outstanding issue other than missing verification** | Have the independent reviewer verify the new evidence, carry forward the actual prior code review outcome (never auto-promoting `CHANGES REQUIRED` or `INSUFFICIENT EVIDENCE`), and sign the **Append-Only Evidence Addendum** in `02-independent-review.md`. Then obtain a fresh human decision meeting all seven approval conditions while preserving the original `HOLD`. |
| **Same version, same commit, different installer/artifact SHA-256** (same-version rebuild) | **Do not use the unchanged-candidate addendum.** Create a **new candidate record** (`candidate-02/`). Repeat build verification, artifact checks, and all applicable installer, upgrade, smoke, and rollback/recovery verification checks (recorded in `candidate-02/01-work-order.md`, reconciled in `candidate-02/02-independent-review.md`, and confirmed in `candidate-02/03-human-release-signoff.md`), obtain an **artifact-focused independent review**, and issue a fresh human decision. |
| **Source commit changes** (new 40-char commit SHA) | Create a new candidate record and repeat required verification and independent review for the new commit. |
| **Packaging, signing, or dependency inputs change** | Create a new candidate record, reassess affected inputs, and repeat artifact-dependent and affected source checks. |
| **Artifact identity cannot be established** | `HOLD`. Obtain complete, verifiable candidate evidence before continuing. |
| **Identical bytes and unchanged inputs** | Existing applicable evidence may be referenced after confirming exact identity. |

For a same-commit rebuild, source-only test evidence may be carried forward **only** when relevant source, dependency, and test inputs are confirmed unchanged and the independent reviewer records that justification in the new candidate's review. If the impact cannot be established, repeat the complete required test set.

**A different SHA-256 always invalidates the previous artifact authorization.** Never overwrite an earlier candidate's decision, and never move or delete historical release tags during rollback.

---

## What This Kit Intentionally Leaves Out

To stay lightweight and portable for solo maintainers, this kit omits CI policy bots, YAML/JSON schemas, custom CLIs, cryptographic attestations/SBOM pipelines, enterprise RBAC or compliance mappings, runtime sandboxes, and external tracker integrations. Add automation only after the plain-Markdown habit proves itself in real releases.

---

## Attribution, Scope & Notice

- **Attribution:** Prepared by the Spark Pit Labs Team.
- **Fictional Example & Testing Scope:** The examples/spl-cinderleaf-v1.5.0/ records are a 100% synthetic illustration—no real application, installer, production deployment, or timed human usability study is represented.
- **No Legal or Compliance Warranty:** These plain-Markdown templates are lightweight engineering workflow aids provided as-is; they are not legal, regulatory, or security compliance advice.
- **License:** [MIT](LICENSE) applies to the starter kit files in this repository only.
