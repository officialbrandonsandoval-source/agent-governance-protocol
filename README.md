# Agent Governance Protocol

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: Draft](https://img.shields.io/badge/Status-v0.1%20Draft-orange.svg)]()

**An open standard for the legal identity, ownership, accountability, and continuity of autonomous business AI agents.**

> AI agents are beginning to operate businesses. No legal framework exists to govern them.
> This protocol is the first attempt to change that.

**Current version:** v0.1 Draft
**Maintainer:** [Operaxon](https://operaxon.com/governance)
**Published:** February 26, 2026

---

## Why This Exists

Autonomous agents now monitor competitors, manage communications, execute workflows, and accumulate years of irreplaceable business context. Yet there is no standard that answers:

- Who owns the agent?
- What happens to it when the business is sold?
- Who is accountable when an agent makes a bad decision?
- How does accumulated agent memory transfer in an acquisition?
- What standards must an agent meet before an enterprise can trust it?

The Agent Governance Protocol provides answers.

---

## The Four Pillars

| Pillar | Purpose | Spec |
|--------|---------|------|
| **Agent Deed of Trust** | Establishes identity, ownership, scope, and principal hierarchy | [spec/AGENT_DEED_OF_TRUST.md](spec/AGENT_DEED_OF_TRUST.md) |
| **Succession Protocol** | Defines transfer, continuity, and termination procedures | [spec/SUCCESSION_PROTOCOL.md](spec/SUCCESSION_PROTOCOL.md) |
| **Certification Standard** | Verifiable compliance framework (Level 1/2/3) | [spec/CERTIFICATION_STANDARD.md](spec/CERTIFICATION_STANDARD.md) |
| **Memory Escrow** | Secure custodial service for agent memory | [spec/MEMORY_ESCROW.md](spec/MEMORY_ESCROW.md) |

---

## The Governance Stack

```
+-----------------------------------------------------+
|              HUMAN OPERATOR (Principal)              |
+-----------------------+-----------------------------+
|           Agent Deed of Trust (Identity)             |
+-----------------------+-----------------------------+
|         Agent Certification (Compliance)             |
+-----------------------+-----------------------------+
|        Agent Memory Escrow (Continuity)              |
+-----------------------+-----------------------------+
|     Agent Succession Protocol (Transfer)             |
+-----------------------+-----------------------------+
|           AUTONOMOUS AGENT (Operator)                |
+-----------------------------------------------------+
```

The stack enforces a single invariant: **the human principal is always above the autonomous agent.** Every layer exists to make that relationship auditable, transferable, and legally enforceable.

---

## Repository Structure

```
agent-governance-protocol/
  FRAMEWORK_V1.md            # Original framework document (prior art)
  README.md                  # This file
  CONTRIBUTING.md            # How to propose changes
  WORKFLOW.md                # Agent operating instructions
  spec/
    AGENT_DEED_OF_TRUST.md   # Pillar 1 specification
    SUCCESSION_PROTOCOL.md   # Pillar 2 specification
    CERTIFICATION_STANDARD.md# Pillar 3 specification
    MEMORY_ESCROW.md         # Pillar 4 specification
  examples/
    deed-of-trust-template.md      # Example Deed of Trust
    certification-checklist.md     # Level 1 compliance checklist
```

---

## Getting Started

**If you're a business operator:** Start with the [Certification Checklist](examples/certification-checklist.md) to assess your current agent governance posture.

**If you're a developer:** Read the [spec documents](spec/) to understand the protocol requirements. See [WORKFLOW.md](WORKFLOW.md) for how to work with this repository.

**If you're a legal professional:** Review the [Agent Deed of Trust](spec/AGENT_DEED_OF_TRUST.md) and [Succession Protocol](spec/SUCCESSION_PROTOCOL.md) for the contractual frameworks.

**If you want to contribute:** Read [CONTRIBUTING.md](CONTRIBUTING.md) for the RFC-style process.

---

## Contributing

We welcome contributions from developers, legal professionals, enterprise architects, and anyone building or governing autonomous agents.

See [CONTRIBUTING.md](CONTRIBUTING.md) for full details. The short version:

1. Open an issue describing the change
2. Fork the repository and create a branch
3. Submit a pull request with your proposed changes
4. Changes are reviewed against the protocol's design principles

---

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share, adapt, and build upon this work for any purpose, including commercial use, with attribution.

---

## Links

- **Governance Portal:** [operaxon.com/governance](https://operaxon.com/governance)
- **Certification Inquiries:** brandon@operaxon.com
- **Framework Origin Document:** [FRAMEWORK_V1.md](FRAMEWORK_V1.md)

---

*Maintained by [Operaxon](https://operaxon.com). Published as an open standard to establish prior art for agent governance.*
