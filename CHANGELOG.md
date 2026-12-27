# Changelog

All notable changes to the AI Release Governance Starter Kit are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-26

### Added
- **Progressive 3-Level Adoption Guide** in `README.md` separating Level 1 (Core Release Gate), Level 2 (Multi-Session & Multi-Agent Continuity), and Level 3 (Public Repo & Open-Source Hygiene).
- `templates/00-ai-session-startup.md` — copy-pasteable AI session startup, read-first checklist, stop triggers, and verified handoff protocol for `AGENTS.md`, assistant instruction files, or fresh chats.
- `templates/04-project-logbook-and-handoff.md` — append-only project logbook, active holds and deviations banner, compact multi-work-order status board, pending human decisions tracker, and readback-verified handoff entries.
- `templates/05-operating-procedures-and-change-control.md` — lightweight operating procedures baseline (active holds/stop orders, unconditional non-author separation, protected assets, 5-stage lifecycle, semantic versioning, and bounded <= 7-day auto-terminating emergency deviations requiring explicit prior written non-author human authorization and preserving non-waivable safeguards including independent review, active Stop Orders, the seven Mandatory Production Approval Eligibility conditions, and tested rollback `RB-01`) plus formal Change Request (`HOLD` status included), 4-Vector Impact Study, and mandatory procedure-promotion eligibility gate.
- `templates/06-public-publishing-checklist.md` — private-to-public hygiene checklist explicitly separating five non-circular public gates (Pre-Push Hygiene Verification, Push/PR Submission Authorization, Hosted Verification, Merge Authorization, and Final Release Sign-Off), with a fail-closed outcome and justified-`N/A` rule, Gate 4 merge-commit vs. squash/rebase identity rule, commit author/committer audits, tests/fixtures/generated-file scans, Keep OUT vs. Keep IN boundaries, and Stop-and-Report-Privately rules.
- Expanded synthetic `examples/spl-cinderleaf-v1.5.0/` worked example with matching `04-project-logbook.md`, `05-procedure-change-request.md`, and `06-public-publishing-checklist.md`.
- `CHANGELOG.md` and `CONTRIBUTING.md`.

### Changed
- **Blind First-Pass Review Split (`README.md` Quick Start Step 4 & `templates/01-work-order.md`):** Physically separated Author Handoff **Part A** (factual check results, rollback status `RB-01`, missing checks, known risks, and boundary confirmation — included in the blind review copy) from **Part B** (author narrative summary — withheld until the independent reviewer records an initial assessment) while preserving the signed original intact.
- **Explicit Rollback Check Tracking (`RB-01`):** Added `RB-01` with complete four-state status vocabulary (`PASS`, `FAIL`, `NOT RUN`, `NOT VERIFIED`; any non-`PASS` keeps release on `HOLD`) across `README.md`, `01-work-order.md`, `02-independent-review.md`, `03-human-release-signoff.md`, and the SPL Cinderleaf example so factual rollback status is always carried into the first-pass review packet.
- **Evidence Provenance (`templates/02-independent-review.md` & `templates/03-human-release-signoff.md`):** Added an explicit `Verification Basis` column (`Independently Reproduced`, `Raw Log Inspected`, `Builder-Reported Only`, `Not Verified`), four-state results on all review areas, and a `What Could Not Be Verified & Residual Limitations` section so builder-reported counts are never confused with independent verification.
- **Gate 4 Merge-Commit Identity Clarification (`README.md`, `templates/03-human-release-signoff.md`, `templates/06-public-publishing-checklist.md`):** Clarified how fast-forward merges, tree-identical PR merge commits, and squashes/rebases that alter tree or artifact bytes or do not preserve the reviewed commit identity (even when the tree SHA is identical) are tracked between Gate 4 (Merge) and Gate 5 (Final Release).
- **Line-Ending Consistency:** Standardized `README.md` from CRLF (in `v1.0.0`) to LF so all repository files use uniform LF line endings.
- Added assigned Independent Reviewer and Repository/Branch fields to `templates/01-work-order.md`, separated public-gate status rows in `templates/03-human-release-signoff.md`, aligned Gate 2/4/5 re-verification triggers and pre-review hygiene phrasing in the Cinderleaf examples, and broadened the usability-testing disclaimer in `README.md` to cover both the kit and its examples.

## [1.0.0] - 2026-12-16

### Added
- Initial 8-file MIT-licensed public release:
  - `README.md` and `LICENSE`
  - `templates/01-work-order.md`, `templates/02-independent-review.md`, `templates/03-human-release-signoff.md`
  - Complete synthetic HOLD worked example under `examples/spl-cinderleaf-v1.5.0/` (`01-work-order.md`, `02-independent-review.md`, `03-human-release-signoff.md`)
