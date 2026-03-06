# Contributing to the Agent Governance Protocol

Thank you for your interest in contributing. This is an open standard, and it gets better with input from diverse perspectives — developers, legal professionals, enterprise architects, policymakers, and anyone building or governing autonomous agents.

---

## How to Contribute

### Reporting Issues

If you find an error, inconsistency, or gap in the specification:

1. Open a GitHub issue.
2. Describe the problem clearly: what you found, where it is, and why it matters.
3. Label it `bug` (for errors) or `enhancement` (for gaps).

### Proposing Changes (RFC Process)

Substantive changes to the specification follow an RFC (Request for Comments) process:

1. **Open an issue** with the `rfc` label.
2. **Describe your proposal:**
   - Which pillar(s) does it affect?
   - What specific change are you proposing?
   - What is the motivation?
   - Are there backwards-compatibility concerns?
3. **Discussion.** The community and maintainers discuss the proposal in the issue. We aim for rough consensus, not unanimity.
4. **Draft a PR.** Once there is consensus, fork the repository, create a branch (`rfc/<description>`), and submit a pull request.
5. **Review.** Maintainers review the PR for consistency with the protocol's design principles.
6. **Merge.** Approved changes are squash-merged into `main`.

### What Makes a Good Proposal

- **Specific.** "Section 3.2 should require X" is better than "the spec should be more secure."
- **Motivated.** Explain the real-world scenario that drives the change.
- **Scoped.** One proposal per issue. Don't bundle unrelated changes.
- **Compatible.** Consider how your change interacts with the other three pillars.

### Small Fixes

Typos, formatting fixes, and link corrections do not need an RFC. Just submit a PR directly.

---

## Design Principles

When evaluating proposals, we prioritize:

1. **Human authority.** The human principal is always above the agent.
2. **Accountability.** Every agent action must be traceable to a responsible party.
3. **Portability.** No vendor lock-in. Agent memory and identity must be transferable.
4. **Simplicity.** The minimum viable governance that actually works. No unnecessary complexity.
5. **Practicality.** Standards that can be implemented today, not aspirational frameworks.

---

## Code of Conduct

Be respectful, constructive, and specific. We're building infrastructure for a future that doesn't exist yet — disagreement is expected and welcome. Bad faith is not.

---

## License

By contributing, you agree that your contributions will be licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
