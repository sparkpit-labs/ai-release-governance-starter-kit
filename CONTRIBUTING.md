# Contributing to AI Release Governance Starter Kit

Contributions that make these plain-Markdown governance templates clearer, safer, or easier for maintainers to adopt are welcome.

## Design Principles

Before proposing a change, keep these guardrails in mind:

1. **Zero dependencies:** Everything in this repository must work in any plain text editor, including offline, with no required CLIs, bots, accounts, or paid services.
2. **Start small:** Preserve the lightweight Level 1 core (Work Order, Independent Review, Human Release Sign-Off) so a solo maintainer can adopt the kit in minutes without enterprise bureaucracy.
3. **Never weaken separation of duties:** Preserve unconditional non-author review and approval, strict separation of public gates (hygiene check, PR push, hosted CI, merge, and final release), non-waivable safeguards, tested rollback requirements, and append-only historical `HOLD` records.
4. **Fictional examples only:** All examples under `examples/` must be 100% synthetic and clearly labeled. Never submit real company logs, private project records, real credentials, personal contact information, or real local machine paths.

## How to Propose a Change

1. **Open an issue or scoped pull request** explaining the concrete operational problem your change solves.
2. **Keep cross-file references consistent:** If you rename a status value, check ID, or section heading in one template, update every affected template, `README.md`, and the matching synthetic files in `examples/`.
3. **Run a public-hygiene pass before submitting:**
   - Verify all relative Markdown links resolve and line endings stay clean LF with no stray trailing whitespace.
   - Check your commits with `git log --format='%H %an <%ae> | %cn <%ce>' <base>..<head>` so only intended public commit metadata is exposed.
   - Confirm zero secrets, real local paths, internal agent handoff signatures, or private tracking IDs appear in your diff or commit messages.
4. **Expect independent review:** All pull requests receive non-author review and explicit non-author human approval before merging.

## Reporting a Privacy or Security Exposure

If you spot an accidental exposure of private data, credentials, or sensitive metadata in this repository, **do not quote the exposed value in a public issue or PR comment**. Report it privately to the repository maintainers with the affected commit SHA and file path.

## License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](LICENSE).
