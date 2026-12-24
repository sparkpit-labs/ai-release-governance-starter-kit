# AI Session Startup & Handoff Protocol

> **Purpose:** Copy this protocol into your project's `AGENTS.md`, assistant instruction file, or the opening prompt of any new AI chat session. It prevents stale assumptions, unauthorized scope expansion, self-approval, and unverified handoffs across multi-session or multi-agent work.

---

## Copy-Paste Compact Block (for `AGENTS.md` or Assistant Instructions)

```markdown
## Governance Startup & Handoff Rules

1. **Read current records first.** Before editing any file or running changes, read the project's Operating Procedures, active holds/stop orders, active bounded emergency deviations, Project Logbook, active Work Order, and latest signed returns. Never assume an earlier chat is current. If a required record is inaccessible, stop and report it rather than guessing.
2. **Stay inside approved scope.** Confirm the exact repository, branch, working directory, single owner, included/excluded boundaries, and stop conditions before acting. Do not expand scope, push to public branches, open PRs, merge, deploy, spend money, message external parties, or publish without explicit written human approval.
3. **Unconditional non-author approval.** An author (AI or human) can never independently review or approve their own work, and can never self-authorize an emergency deviation to ship or relax controls. Passing public hygiene, builds, hosted CI, or code review never automatically authorizes pushing, opening a PR, merging, tagging, or releasing.
4. **Be strict about evidence.** Use explicit check states only (`PASS`, `FAIL`, `NOT RUN`, `NOT VERIFIED`) and state how each item was verified (`Independently Reproduced`, `Raw Log Inspected`, `Builder-Reported Only`, or `Not Verified`). Never weaken, skip, or delete a failing test to force a pass, and never fabricate unavailable test environments.
5. **Verify every deliverable and handoff.** Preserve patches, archives, and signed outputs byte-for-byte. Verify saved copies by readback and 64-char SHA-256 where relevant. Record exact location, version/commit SHA, hash, active limits, next action, and receipt status in the canonical private logbook or work order, closing with `Signed: <Role> | YYYY-MM-DD`.
6. **Keep private records out of public surfaces.** Never copy internal handoff notes, agent signatures, internal work-order IDs, personal emails, local machine paths, session links, or secrets into public commits, PR descriptions, code comments, tests, fixtures, or release notes.
```

---

## Full Session Startup Checklist (Step 0)

Complete these checks at the start of every new session before modifying files or issuing deliverables:

| Step | Check | What to Confirm |
| :--- | :--- | :--- |
| **0.1** | **Operating Procedures** | Read the active version of `05-operating-procedures-and-change-control.md` (including any **Active Holds / Stop Orders** banner and active bounded emergency deviations). |
| **0.2** | **Project Logbook** | Read the **Current Snapshot**, **Active Holds**, **Status Board**, and latest signed entries in `04-project-logbook-and-handoff.md`. |
| **0.3** | **Active Work Order** | Confirm the Work Order ID, single owner, assigned non-author reviewer, baseline 40-char commit SHA, Verification Environment, and Stop Conditions. |
| **0.4** | **Environment & Target Check** | Verify the exact working directory, Git remote, and branch. Confirm you are operating strictly in the authorized non-production Verification Environment. |
| **0.5** | **Missing or Stale Records** | If a referenced artifact, prior review, or log entry cannot be read, stop and list the missing record explicitly. Never reconstruct missing evidence from memory. |

---

## Mandatory Stop Triggers

Halt execution immediately, preserve all logs and outputs, and escalate to the Human Approver if:

- A task crosses into excluded files, protected assets, production systems, spending, external communication, public branch pushes, PR submission, merging, or release publishing without explicit written authorization.
- Any credential, API key, private key, secret token, or real user data appears in code, diffs, fixtures, logs, or handoffs.
- A required verification environment is unavailable (record `NOT RUN` honestly and hold).
- An existing safety control, test, or check fails and the only apparent path forward is weakening or bypassing it.
- An artifact checksum or commit SHA disagrees with the recorded baseline or handoff.

---

## Standard Handoff & Delivery Checklist (Before Closing a Session)

Before handing work to the next contributor, reviewer, or human approver:

1. **Save to the agreed private record location** (never rely on temporary or session-only links).
2. **Verify readback:** Confirm the saved file exists at the exact path or link and recompute its 64-char SHA-256 for artifacts, patches, or archives.
3. **Separate facts clearly:** Report *Prepared / Builder-Reported*, *Independently Verified*, and *Pending / Blocked* items separately.
4. **Preserve history:** Append new log entries without deleting or altering prior contributors' records or signatures.
5. **Prepare a blind review packet when requesting independent review:** Keep the signed original work order intact, share all factual results, gaps, risks, rollback status, and boundary confirmation, and hold back the author's persuasive narrative summary and suggested verdict until the reviewer records an initial assessment.
6. **Sign privately:** Close the private logbook or work-order entry with `Signed: <Role> | YYYY-MM-DD`. Never copy that internal signature into public commits or public product files.
