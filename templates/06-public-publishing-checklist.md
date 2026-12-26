# Public Publishing & Privacy Hygiene Checklist

> **Authority & Gate Separation Notice:** This checklist records **Public Hygiene Verification ONLY** (`PASS` / `FAIL` / `INCOMPLETE`). Passing public hygiene **never** authorizes pushing a branch, opening a PR, running hosted CI, merging, tagging, or publishing a release. Conversely, a release `HOLD` (for missing tests, rollback, or pending sign-off) does **not** make a clean hygiene inspection fail—keep hygiene verification strictly separate from every publication decision to avoid circular approval gates.
>
> **Private Record Notice:** Store the completed, signed checklist in your **private** release folder—never publish internal sign-off notes or private audit logs into the public repository.

---

## Five Separate Public-Surface Gates (None Automatically Authorizes Another)

| Gate | Question Answered | Permitted Outcome | Decided By |
| :--- | :--- | :--- | :--- |
| **1. Pre-Push Public Hygiene Verification (This Checklist)** | Are the outgoing candidate tree, tests, generated files, and commit metadata free of secrets, private data, and policy leaks? | `PASS` / `FAIL` / `INCOMPLETE` | Contributor + Independent Non-Author Reviewer (advisory only) |
| **2. Public Push / PR Submission Authorization** | May this clean, hygiene-verified branch be pushed and opened as a PR (for example, so required hosted CI can run)? | `AUTHORIZED` / `HELD` / `NOT APPLICABLE` | Human Owner (written grant; grants zero merge or release authority) |
| **3. Hosted / Post-PR Verification** | Did hosted CI, required status checks, and any PR-level metadata checks pass? | `PASS` / `FAIL` / `NOT RUN` / `NOT APPLICABLE` | Independent Reviewer inspecting raw hosted logs (grants zero merge or release authority) |
| **4. Public Merge Authorization** | May the exact reviewed PR head commit be merged into the protected target branch? | `AUTHORIZED` / `HELD` / `REJECTED` / `NOT APPLICABLE` | Eligible Non-Author Human Approver (distinct from tagging/distribution unless explicitly combined) |
| **5. Final Release / Distribution Sign-Off (`03-human-release-signoff.md`)** | May the exact verified artifact/tag be released to production users? | `APPROVE` / `HOLD` / `REJECT` | Eligible Non-Author Human Approver meeting all 7 Mandatory Approval Conditions |

### Gate 4 Merge-Commit & Squash-Commit Identity Rule

- **Fast-forward merge:** Keeps the exact reviewed candidate commit SHA unchanged on the target branch.
- **PR merge commit (preserving reviewed parent & identical tree):** When Gate 4 creates a merge commit whose second parent is the exact reviewed candidate commit and whose resulting Git tree SHA is **byte-identical** (zero file or artifact changes), record both the reviewed candidate commit SHA and the merge commit SHA (confirming identical tree SHA and approved merge-commit author/committer identity). No code re-review is required when the tree is unchanged.
- **Squash, rebase, or any tree/artifact byte change:** If Gate 4 alters the Git tree SHA, changes any file or artifact SHA-256, or rewrites commits without preserving the reviewed commit identity, treat the result as a **new candidate** (`candidate-02/`) and verify/re-review before Gate 5.

### Fail-Closed Hygiene Outcome & `NOT APPLICABLE` Rule

Every individual row below must use one explicit state: `PASS`, `FAIL`, `NOT RUN`, `NOT VERIFIED`, or `N/A` *(legitimately inapplicable at the current inspection stage only)*.

- **`PASS` (for the stated `Inspection Stage` and `Scope Verified`):** Permitted **ONLY** when every applicable check for that stage is `PASS` with recorded evidence and zero `FAIL`, `NOT RUN`, or `NOT VERIFIED` checks remain for that stage.
- **`FAIL`:** Mandatory if **any** check is `FAIL` or any secret, personal-data, or private-record exposure is detected (triggers Section 5 Stop-and-Report Privately immediately).
- **`INCOMPLETE` (Fail-Closed — Blocks Next Gate):** Mandatory if **any** applicable check for the stated stage is blank, `NOT RUN`, or `NOT VERIFIED`, OR if any `N/A` entry lacks an explicit written justification and re-verification trigger.
- **`N/A` (`NOT APPLICABLE`):** Permitted **ONLY** when a surface genuinely does not exist at the stated inspection stage (for example: PR title/body or merge commit metadata during a Pre-Push check before any PR exists, or upstream fork commits in a non-fork repository). Every `N/A` row must state **(a)** why the surface does not exist at this stage and **(b)** the exact later gate (`Gate 2`, `Gate 4`, or `Gate 5`) where that surface must be verified before proceeding. An unjustified `N/A` is treated as `INCOMPLETE`.

---

## Release Surface Metadata

| Field | Value |
| :--- | :--- |
| **Work Order / Candidate ID** | `<WO-ID / CAND-01>` |
| **Public Repository / Surface** | `<org/repo, docs site, or release asset target>` |
| **Inspection Stage** | `Pre-Push / Pre-PR` / `Post-PR Pre-Merge` / `Pre-Tag / Pre-Release` |
| **Target Branch / PR / Tag** | `<main / PR #N (or "Not opened yet") / vX.Y.Z (or "Not created yet")>` |
| **Public Base Commit (40-char)** | `<40-char-public-base-sha or "NEW PUBLIC REPO (no prior base)">` |
| **Candidate Head Commit (40-char)** | `<40-char-candidate-head-sha or "LOCAL STAGING TREE ONLY (no commit yet)">` |
| **Hygiene Checked By** | `<Contributor Role>` |
| **Hygiene Independently Reviewed By** | `<Distinct Non-Author Reviewer Role>` |
| **Public Hygiene Verification Outcome** | `PASS` / `FAIL` / `INCOMPLETE` *(hygiene check only; never authorizes push, PR, merge, or release)* |
| **Date** | `YYYY-MM-DD` |

---

## 1. Commit Identity Audit (Both Author AND Committer Fields)

Inspect **every** commit newly reachable via the branch, PR, tag, or release (including merge and squash commits). In public forks of third-party projects, verify all your project's/agent's commits while preserving upstream third-party contributor history unchanged. If no outgoing Git commit exists yet, mark commit-identity rows `NOT RUN (RE-VERIFY BEFORE GATE 2 PUSH)` rather than passing them early.

**Verification Command:**
```text
# Incremental change against an existing public base or previous public tag:
git log --format='%H %an <%ae> | %cn <%ce>' <public-base>..<head>

# Brand-new public repository or first public snapshot (no prior base):
git log --format='%H %an <%ae> | %cn <%ce>' <head>
```

| Check | Result | Notes / Evidence |
| :--- | :--- | :--- |
| Every outgoing project commit uses an approved public email or an ID-form GitHub noreply address (`<ID+login@users.noreply.github.com>`) in **both** author and committer fields (no personal emails, retired domains, or legacy non-ID noreply addresses). | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Commit count checked + command ref, or N/A justification + re-verify before Gate 2 push>` |
| Display names use only approved public attribution (e.g., team/org name or approved maintainer name); no private org aliases or unapproved personal names appear in commit metadata. | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Observed author/committer names>` |

---

## 2. Complete Surface Content Review (Including Tests & Generated Files)

Inspect **every** artifact that will become public—not just `src/`. Do not widen scanner exclusions or disable safety scripts to clear a warning.

| Surface | Checked? | Result | Notes |
| :--- | :--- | :--- | :--- |
| Source code and configuration files | `YES / NO` | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Automated scan + manual review ref>` |
| Tests, test fixtures, and sample data | `YES / NO` | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Confirm synthetic fixtures only>` |
| Documentation, READMEs, examples, and docs site output | `YES / NO` | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Verify links, accurate claims, no private refs>` |
| Commit messages, PR title/body, branch/tag names, and release notes | `YES / NO` | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Confirm no internal task IDs or agent handoff text; if not yet created, mark N/A with exact trigger: Gate 2 (PR title/body), Gate 4 (merge commit metadata), Gate 5 (release notes & tag metadata)>` |
| Generated files (lockfiles, manifests, build outputs, release archives) | `YES / NO` | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Verify no embedded local paths or private URLs>` |

---

## 3. Keep OUT vs. Keep IN Verification

| Category | Requirement | Result |
| :--- | :--- | :--- |
| **Credentials & Secrets (KEEP OUT)** | Zero API keys, tokens, passwords, private SSH/signing keys, `.env` values, or secret URLs. | `PASS / FAIL / NOT RUN / NOT VERIFIED` |
| **Personal & Local Machine Data (KEEP OUT)** | Zero personal emails, phone numbers, home addresses, real usernames, or real local machine paths (e.g., `C:\Users\<real-user>\...` or `/Users/<real-user>/...`). | `PASS / FAIL / NOT RUN / NOT VERIFIED` |
| **Internal Governance Artifacts (KEEP OUT)** | Zero internal handoff notes, agent session links, operational signatures (`Signed: <Agent> \| ...`), internal work-order/task IDs (except clearly labeled fictional templates/examples), internal logbook entries, or private allowlists. | `PASS / FAIL / NOT RUN / NOT VERIFIED` |
| **Private Project Aliases & Unverified Claims (KEEP OUT)** | Zero private R&D codenames, internal repo names, or claims of testing/compliance that were not actually run. | `PASS / FAIL / NOT RUN / NOT VERIFIED` |
| **Required Legal & Upstream Notices (KEEP IN)** | Preserve copyright notices, `LICENSE` text, upstream contributor attribution and fork history, approved public attribution, and clearly labeled fictional examples. | `PASS / FAIL / NOT RUN / NOT VERIFIED` |

---

## 4. Private-to-Public Promotion & History Hygiene

| Check | Result | Notes |
| :--- | :--- | :--- |
| No private R&D branch or staging ancestry is pushed directly to the public repository (submit via clean reviewed PR or separately approved clean root snapshot). | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Verify git log --graph / parent commits>` |
| No private git notes, replace refs, tags, or temporary test artifacts are included in outgoing objects. | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Ref/object check>` |
| All existing local/repository public-safety checks pass without weakening or skipping any control (note hosted post-PR checks separately under Gate 3). | `PASS / FAIL / NOT RUN / NOT VERIFIED / N/A` | `<Safety script / check ref>` |

---

## 5. Stop-and-Report Privately Rule (Non-Waivable — On Any Exposure)

If any check above finds an accidental exposure:
1. **STOP** the push, PR, merge, tag, or release immediately (`Public Hygiene Verification Outcome = FAIL`).
2. **Do NOT quote the exposed secret, personal data, or private value** in any public commit message, PR comment, issue, or release note.
3. **Report privately** to the Human Owner with the repository, ref/branch, commit SHA, and affected file path.
4. **History warning:** An ordinary follow-up PR does **not** erase earlier commits, forks, pull-request refs, or downloaded copies. History rewrites, force-pushes, tag deletions, or visibility changes require a separate incident plan explicitly approved in writing by an eligible non-author Human Approver.

---

## 6. Hygiene Verification Sign-Off & Separate Public-Gate Status

- **Public Hygiene Verification Outcome (Gate 1 Only):** `PASS` / `FAIL` / `INCOMPLETE`
- **Scope Verified:** `<Exact tree, commit range, or surfaces verified; explicitly list any not-yet-created PR/tag/release text that must be re-checked before Gate 2 / Gate 4 / Gate 5>`
- **Unresolved Hygiene Exposures:** `NONE` / `<List privately>`
- **Recorded In Private Logbook / Work Order:** `<Private logbook or release-records path>`

**Separate Public-Gate Status (Informational Snapshot — Never Conflated With Hygiene Outcome Above):**
- **Gate 2 — Public Push / PR Submission Authorization:** `HELD` / `AUTHORIZED` / `NOT APPLICABLE` *(Authorizing human & ref: `<Ref>`)*
- **Gate 3 — Hosted / Post-PR Verification:** `NOT RUN` / `PASS` / `FAIL` / `NOT APPLICABLE` *(Hosted run ref: `<Ref>`)*
- **Gate 4 — Public Merge Authorization:** `HELD` / `AUTHORIZED` / `REJECTED` / `NOT APPLICABLE` *(Authorizing non-author human & ref: `<Ref>`)*
- **Gate 5 — Final Production Release Sign-Off:** `See 03-human-release-signoff.md` (`HOLD` / `APPROVE` / `REJECT`)

`Hygiene Checked By: <Contributor Role> | YYYY-MM-DD`
`Hygiene Independently Reviewed By: <Distinct Non-Author Reviewer> | YYYY-MM-DD`
