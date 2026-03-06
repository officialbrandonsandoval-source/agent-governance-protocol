# Agent Certification Checklist — Level 1 (Operational)

Use this checklist to assess whether your agent meets Level 1 certification requirements under the Agent Governance Protocol.

---

## Instructions

For each requirement, mark the status:
- **Pass** — Requirement fully met with evidence available
- **Partial** — Requirement partially met; remediation needed
- **Fail** — Requirement not met
- **N/A** — Not applicable (provide justification)

Complete all items. Level 1 certification requires all applicable requirements to pass.

---

## Agent Information

| Field | Value |
|-------|-------|
| Agent Name | |
| Agent ID | |
| Assessment Date | |
| Assessor | |

---

## Checklist

### 1.1 — Active Deed of Trust

| Question | Answer |
|----------|--------|
| Does the agent have a Deed of Trust document? | Yes / No |
| Is the Deed of Trust in ACTIVE state? | Yes / No |
| Was the Deed signed by the primary principal? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Link to Deed of Trust document.

---

### 1.2 — Principal Hierarchy

| Question | Answer |
|----------|--------|
| Is a principal hierarchy defined in the Deed? | Yes / No |
| Is the top-ranked principal a named human or human role? | Yes / No |
| Are conflict resolution rules documented? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Reference to principal hierarchy section of Deed.

---

### 1.3 — Human Override

| Question | Answer |
|----------|--------|
| Is there a mechanism for humans to override agent decisions? | Yes / No |
| Is the override mechanism documented? | Yes / No |
| Has the override mechanism been tested in the last 12 months? | Yes / No |
| Can override be executed in under 60 seconds? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Override mechanism documentation; test results with timestamps.

---

### 1.4 — Irreversible Action Controls

| Question | Answer |
|----------|--------|
| Does the Deed define autonomous vs. authorized actions? | Yes / No |
| Are irreversible actions classified as authorized (requiring approval)? | Yes / No |
| Is there a mechanism preventing unauthorized irreversible actions? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Operational scope section of Deed; runtime enforcement documentation.

---

### 1.5 — Audit Log

| Question | Answer |
|----------|--------|
| Does the agent maintain an audit log of all actions? | Yes / No |
| Is the audit log append-only (immutable)? | Yes / No |
| Are log entries retained for at least 12 months? | Yes / No |
| Do log entries include: timestamp, action, outcome, and authorization reference? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Sample audit log entries; retention policy documentation.

---

### 1.6 — Agent Identity Documentation

| Question | Answer |
|----------|--------|
| Is `agent_id` recorded? | Yes / No |
| Is `agent_name` recorded? | Yes / No |
| Is `model` recorded? | Yes / No |
| Is `version` recorded? | Yes / No |
| Is `deployment_date` recorded? | Yes / No |
| **Status** | Pass / Partial / Fail |

**Evidence:** Agent identity record or Deed of Trust header.

---

## Summary

| Requirement | Status |
|-------------|--------|
| 1.1 Active Deed of Trust | |
| 1.2 Principal Hierarchy | |
| 1.3 Human Override | |
| 1.4 Irreversible Action Controls | |
| 1.5 Audit Log | |
| 1.6 Agent Identity Documentation | |

**Overall Assessment:** Pass / Fail

**Assessor Notes:**

---

**Next steps after Level 1:**
- Review [Level 2 (Trusted) requirements](../spec/CERTIFICATION_STANDARD.md) to plan your path to higher certification.
- Engage a third-party auditor for Level 2+ assessment.

---

*This checklist follows the Agent Certification Standard (Pillar 3) of the Agent Governance Protocol v0.1.*
