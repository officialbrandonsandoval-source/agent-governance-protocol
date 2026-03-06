# Agent Certification Standard

**Status:** Draft
**Version:** 0.1.0
**Date:** 2026-02-26
**Pillar:** 3 of 4
**License:** CC BY 4.0

---

## Abstract

The Agent Certification Standard defines a three-tiered compliance framework for business AI agents. It provides verifiable criteria that operators, clients, insurers, and acquirers can use to assess whether an agent meets minimum standards for safety, accountability, and operational reliability.

## Motivation

Enterprise clients will not trust an autonomous agent without assurance. Insurers will not underwrite liability without a compliance baseline. Acquirers will not value an agent without verifiable operational standards.

The certification framework answers a simple question: **does this agent meet a known standard of governance?**

Three levels allow organizations to adopt governance incrementally — starting with basic operational compliance and progressing to enterprise-grade readiness.

---

## Specification

### Level 1 — Operational

Level 1 certifies that an agent has the foundational governance structures in place.

| # | Requirement | Verification |
|---|-------------|--------------|
| 1.1 | Agent operates under an active Deed of Trust | Deed document exists and is in ACTIVE state |
| 1.2 | Principal hierarchy is defined with a human at the top | Deed includes principal hierarchy; top principal is a named human or human role |
| 1.3 | Human override is available at all times | Override mechanism documented and tested; latency < 60 seconds |
| 1.4 | Agent cannot take irreversible actions without authorization | Operational scope defines authorized vs. autonomous actions; irreversible actions require approval |
| 1.5 | Audit log maintained for all agent actions | Log exists, is append-only, and retains entries for minimum 12 months |
| 1.6 | Agent identity is documented | `agent_id`, `agent_name`, `model`, `version`, and `deployment_date` are recorded |

**Certification validity:** 12 months from date of certification.

### Level 2 — Trusted

Level 2 certifies that an agent's data practices and operational boundaries meet a higher bar. All Level 1 requirements MUST be met.

| # | Requirement | Verification |
|---|-------------|--------------|
| 2.1 | All Level 1 requirements met | Valid Level 1 certification or concurrent assessment |
| 2.2 | Agent memory is encrypted at rest | Minimum AES-256; encryption key management documented |
| 2.3 | Memory access is controlled | Access control list exists; access logged; no unauthorized access in audit period |
| 2.4 | Operational scope is enforced at runtime | Agent runtime validates actions against defined scope before execution |
| 2.5 | Agent does not exceed defined scope | No scope violations recorded in audit period, or all violations were caught and blocked |
| 2.6 | Failure modes are documented and tested | Failure mode document exists; recovery procedures tested within last 12 months |
| 2.7 | Third-party audit conducted | Independent audit of agent behavior completed within last 12 months |

**Certification validity:** 12 months from date of certification. Annual audit required for renewal.

### Level 3 — Enterprise

Level 3 certifies that an agent is ready for enterprise deployment, acquisition due diligence, and insurance underwriting. All Level 2 requirements MUST be met.

| # | Requirement | Verification |
|---|-------------|--------------|
| 3.1 | All Level 2 requirements met | Valid Level 2 certification or concurrent assessment |
| 3.2 | Succession Protocol documented and tested | Succession plan exists per Pillar 2; tabletop exercise completed within last 12 months |
| 3.3 | Memory Escrow in place | Escrow provider designated; backups verified; export tested within last 12 months |
| 3.4 | Insurance-grade liability framework | Liability assignment in Deed of Trust reviewed by legal counsel; insurance policy in force |
| 3.5 | Regulatory compliance verified | Agent operations comply with applicable regulations in operating jurisdiction; compliance review documented |
| 3.6 | SLA guarantees documented | Availability and accuracy targets defined; monitoring in place; SLA met in prior period |
| 3.7 | Incident response plan | Documented procedure for agent malfunction, security breach, or scope violation; tested within last 12 months |

**Certification validity:** 12 months from date of certification. Annual audit required for renewal. Continuous monitoring recommended.

---

### Certification Process

```
1. SELF-ASSESSMENT
   Operator completes certification checklist for target level
        |
2. EVIDENCE COLLECTION
   Operator gathers documentation, logs, test results
        |
3. SUBMISSION
   Operator submits assessment and evidence to certification authority
        |
4. REVIEW
   Certification authority reviews submission
   (Level 2+: includes independent audit)
        |
5. CERTIFICATION ISSUED (or REMEDIATION REQUIRED)
   Certificate includes: agent_id, level, date, expiry, certifying authority
        |
6. ANNUAL RENEWAL
   Repeat from step 1 before expiry
```

### Certification Record

A certification record MUST include:

| Field | Type | Description |
|-------|------|-------------|
| `agent_id` | UUID | The certified agent's unique identifier |
| `certification_level` | integer (1-3) | The level achieved |
| `certified_date` | ISO 8601 | Date certification was granted |
| `expiry_date` | ISO 8601 | Date certification expires |
| `certifying_authority` | string | The organization that issued the certification |
| `audit_reference` | string | Reference to the audit report (Level 2+) |

---

## Examples

See [examples/certification-checklist.md](../examples/certification-checklist.md) for a Level 1 compliance checklist.

## Reference Implementation Notes

A compliant implementation SHOULD:

1. Provide a machine-readable certification record (JSON) alongside any human-readable certificate.
2. Expose a verification endpoint or registry where third parties can confirm an agent's certification status.
3. Integrate scope enforcement directly into the agent runtime (for Level 2+).
4. Generate audit-ready logs that map directly to certification requirements.
5. Support automated self-assessment against the checklist criteria.

Operaxon operates as the initial certification authority. Third-party certification authorities may be accredited under future versions of this standard.

Operaxon maintains a reference implementation at [operaxon.com/governance](https://operaxon.com/governance).
