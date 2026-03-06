# Workflow — Agent Operating Instructions

This document defines how a coding agent should interact with the Agent Governance Protocol repository.

---

## Repository Overview

This repository contains the specification for the Agent Governance Protocol, an open standard for governing autonomous business AI agents. The content is organized as:

- **Root documents:** README.md, FRAMEWORK_V1.md, CONTRIBUTING.md, this file
- **Specifications:** `spec/` — the four pillar specifications
- **Examples:** `examples/` — templates and checklists

## What You Can Modify

| Path | Modification Rules |
|------|--------------------|
| `spec/*.md` | Spec changes require an RFC (see CONTRIBUTING.md). Do not modify without an approved proposal. |
| `examples/*.md` | May be updated to reflect current spec. New examples welcome via PR. |
| `README.md` | Update to reflect structural changes. Keep in sync with spec status. |
| `FRAMEWORK_V1.md` | **Do not modify.** This is the original prior art document. |
| `CONTRIBUTING.md` | Process changes require maintainer approval. |
| `WORKFLOW.md` | Update when repository conventions change. |

## How to Propose Spec Changes

1. Open a GitHub issue with the `rfc` label.
2. Include: which pillar is affected, what you want to change, and why.
3. Discuss in the issue until there is rough consensus.
4. Fork, branch from `main`, make changes, and submit a PR referencing the issue.
5. The PR must include updates to the spec version number (bump the patch or minor version).
6. Maintainer reviews and merges.

## Versioning

This project uses semantic versioning for each specification document independently.

- **Patch** (0.1.x): Clarifications, typo fixes, non-normative changes
- **Minor** (0.x.0): New requirements, new sections, substantive changes
- **Major** (x.0.0): Breaking changes to the protocol structure

When updating a spec version:
1. Update the `Version:` field in the spec document header.
2. Add a changelog entry at the bottom of the spec (if a changelog section exists).
3. Update any references in README.md if the status changes.

## Testing Requirements

There are no automated tests for specification documents. However:

- All Markdown files must render correctly on GitHub.
- Internal links must resolve (no broken cross-references).
- Examples must be consistent with the current spec versions.
- Tables must be properly formatted.

Before submitting a PR, verify:
```bash
# Check for broken internal links (if you have markdown-link-check installed)
find . -name '*.md' -not -path './.git/*' | xargs markdown-link-check

# Or manually verify links render on GitHub after pushing to your fork
```

## Branch Strategy

- `main` is the canonical branch. All published specs are on `main`.
- Feature branches should be named: `rfc/<short-description>` (e.g., `rfc/add-memory-format-v2`).
- Squash merge is preferred for spec changes to keep history clean.

## Commit Message Convention

```
<type>: <short description>

Types:
  feat:     New spec content or new documents
  fix:      Corrections to existing spec content
  docs:     Non-normative documentation changes
  chore:    Repository maintenance (CI, formatting, etc.)
  rfc:      RFC proposal or discussion updates
```

## For AI Agents Working on This Repo

If you are an AI agent contributing to this repository:

1. Read FRAMEWORK_V1.md first — it is the source of truth for the protocol's intent.
2. Read all four spec documents before making changes to any one of them — the pillars are interdependent.
3. Do not invent new pillars or governance concepts without an RFC.
4. Preserve the existing document structure and formatting conventions.
5. When in doubt, open an issue rather than submitting a PR.
