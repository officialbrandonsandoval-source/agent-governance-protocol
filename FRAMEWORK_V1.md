# Agent Governance Protocol v1.0
**Published:** February 26, 2026  
**Author:** Brandon Sandoval, Operaxon  
**Status:** Public Draft — Establishing Prior Art  
**License:** CC BY 4.0 — Share freely with attribution

---

## The Problem Nobody Is Asking About

AI agents are beginning to operate businesses autonomously. They monitor competitors, manage communications, execute workflows, make operational decisions, and accumulate years of irreplaceable business context.

And yet: no legal framework exists to answer the most fundamental questions about them.

- **Who owns the agent?**
- **What happens to it when the business is sold?**
- **Who is accountable when an autonomous agent makes a bad decision?**
- **How does an agent's accumulated memory transfer in an acquisition?**
- **What standards must an agent meet before an enterprise client can trust it?**

These are not hypothetical questions. They are questions that will define the next decade of business law, insurance, and enterprise technology adoption. The companies, attorneys, and insurers who have frameworks for these questions in 2026 will own the conversation in 2030.

This document is the first attempt to define those frameworks.

---

## The Four Pillars of Agent Governance

### Pillar 1: Agent Deed of Trust

**Definition:** A formal legal document establishing the identity, ownership, operational scope, and principal hierarchy of a business AI agent.

**What it covers:**
- Agent identity (name, model, deployment date, version)
- Principal hierarchy (who the agent serves and in what order of priority)
- Operational scope (what the agent is authorized to do autonomously vs. with approval)
- Data custody (where agent memory is stored and who controls access)
- Liability assignment (who is accountable for agent decisions within scope)
- Override and shutdown protocols (who can pause or terminate the agent and under what conditions)

**Why it matters:** Without a Deed of Trust, a business agent is legally undefined. When the agent executes an action that results in a business outcome — a missed opportunity, a sent communication, a logged decision — there is no framework for accountability. The Deed of Trust creates that framework.

**The Operaxon Standard:** Every agent deployed by Operaxon operates under a Agent Deed of Trust executed before deployment. The principal hierarchy always places the human operator above the agent. The agent never takes irreversible action without explicit authorization.

---

### Pillar 2: Agent Succession Protocol

**Definition:** A structured process for the transfer, continuity, or termination of a business AI agent when the operating entity changes.

**Triggering events:**
- Business sale or acquisition
- Founder death or incapacitation
- Partnership dissolution
- Bankruptcy or restructuring
- Voluntary retirement of the agent

**What must transfer:**
- Agent identity configuration (name, mission, values)
- Accumulated memory (business context, competitive intelligence, relationship history)
- Operational integrations (tools, APIs, accounts the agent accesses)
- Principal hierarchy update (new operator takes precedence)

**What must be decided:**
- Does the buyer have the right to receive the agent's accumulated memory?
- Can the agent's identity be modified by the new operator?
- What is the retention period for the previous operator's data after transfer?

**The Operaxon Standard:** Agent memory is the intellectual property of the operating entity (the business), not the deployment vendor. In a business sale, agent memory transfers with the business unless explicitly excluded. Memory is encrypted and stored in a format exportable to any compliant runtime.

---

### Pillar 3: Agent Certification Standard

**Definition:** A verifiable compliance framework that confirms a business AI agent meets minimum standards for safety, accountability, and operational reliability.

**Certification levels:**

**Level 1 — Operational**
- Agent has a defined principal hierarchy
- Agent operates under a Deed of Trust
- Human override is available at all times
- Agent cannot take irreversible actions without authorization
- Audit log maintained for all agent actions

**Level 2 — Trusted**
- All Level 1 requirements met
- Agent memory is encrypted and access-controlled
- Agent has defined operational scope and does not exceed it
- Failure modes are documented and tested
- Third-party audit of agent behavior conducted annually

**Level 3 — Enterprise**
- All Level 2 requirements met
- Agent Succession Protocol documented and tested
- Insurance-grade liability framework in place
- Regulatory compliance verified for operating jurisdiction
- SLA guarantees on agent availability and accuracy

**Why it matters:** Enterprise clients, insurers, and acquirers will require agent certification before trusting, insuring, or acquiring a business that depends on autonomous agents. The company that defines the certification standard controls the market entry criteria.

---

### Pillar 4: Agent Memory Escrow

**Definition:** A secure, structured custodial service for business AI agent memory — ensuring it is preserved, portable, and protected regardless of vendor relationship.

**The problem it solves:** Today, if an AI deployment vendor closes or the client relationship ends, the accumulated intelligence of the agent may be lost. Years of business context, competitive intelligence, and operational learning could disappear. This creates a dangerous dependency.

**What Agent Memory Escrow provides:**
- Regular encrypted backups of agent memory in vendor-neutral format
- Custodial storage independent of the deployment vendor
- Access controlled by the business operator, not the vendor
- Export capability to any compliant agent runtime
- Chain of custody documentation for legal purposes

**The Operaxon Standard:** Every client's agent memory is backed up weekly in encrypted, portable format. The client holds the encryption key. Operaxon cannot access client memory without explicit authorization. If the client relationship ends, the client receives a full memory export within 30 days.

---

## The Governance Stack

```
┌─────────────────────────────────────────────────────┐
│              HUMAN OPERATOR (Principal)              │
├─────────────────────────────────────────────────────┤
│           Agent Deed of Trust (Identity)             │
├─────────────────────────────────────────────────────┤
│         Agent Certification (Compliance)             │
├─────────────────────────────────────────────────────┤
│        Agent Memory Escrow (Continuity)              │
├─────────────────────────────────────────────────────┤
│     Agent Succession Protocol (Transfer)             │
├─────────────────────────────────────────────────────┤
│           AUTONOMOUS AGENT (Operator)                │
└─────────────────────────────────────────────────────┘
```

---

## Why This Matters Now

The Anthropic acquisition of Vercept (February 25, 2026) signals that AI agents will soon be capable of operating any computer software autonomously — not just tools with APIs, but any application a human can use. When that capability lands in production, the volume and consequence of autonomous agent actions will increase by an order of magnitude.

The governance questions above will shift from theoretical to urgent within 12–18 months.

The organizations that have frameworks, certifications, and legal infrastructure in place before the urgency arrives will define the standards. Everyone else will comply with them.

---

## Open Standard Commitment

This framework is published as an open standard under Creative Commons Attribution 4.0. Any organization may implement, extend, or build upon it — with attribution.

Operaxon will maintain the canonical reference implementation and certification authority.

**Contributing:** github.com/operaxon/agent-governance-protocol  
**Certification inquiries:** brandon@operaxon.com  
**Framework version history:** All versions published publicly with timestamps.

---

*Published February 26, 2026 by Brandon Sandoval, Operaxon.*  
*This document establishes public prior art for the Agent Governance Protocol framework.*
