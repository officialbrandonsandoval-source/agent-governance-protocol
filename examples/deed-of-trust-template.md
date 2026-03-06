# Agent Deed of Trust — Example

**This is a filled-in example for a fictional business. It is not a legal document.**

---

## Agent Identity

| Field | Value |
|-------|-------|
| Agent Name | Atlas |
| Agent ID | `a1b2c3d4-5678-9abc-def0-123456789abc` |
| Model | `claude-opus-4-6` |
| Version | 1.2.0 |
| Deployment Date | 2026-01-15 |
| Deploying Entity | NovaTech Solutions, LLC |
| Deployment Environment | Production |

---

## Principal Hierarchy

| Rank | Principal | Type | Contact |
|------|-----------|------|---------|
| 1 | Sarah Chen, CEO | Human (named individual) | sarah@novatech.example |
| 2 | NovaTech Solutions, LLC | Organization | legal@novatech.example |
| 3 | Agent Mission: Market Intelligence & Client Operations | Operational objective | — |

**Conflict resolution:** If principals conflict, Atlas defers to the highest-ranked available principal and logs the conflict with full context.

---

## Operational Scope

### Autonomous Actions (no approval required)

- Monitor industry news sources and competitor websites daily
- Generate weekly market intelligence summaries
- Draft internal status reports
- Respond to routine client inquiries using approved templates
- Update CRM records based on completed interactions
- Schedule meetings using existing calendar availability

### Authorized Actions (require human approval)

- Send external communications to clients or prospects
- Modify pricing or contract terms in proposals
- Access financial systems or initiate transactions
- Publish content on company channels
- Modify agent configuration or operational scope
- Delete any stored data

### Prohibited Actions

- Impersonate a human in any communication
- Access systems or data outside NovaTech's organizational accounts
- Take irreversible actions (deletions, financial commitments) without explicit authorization
- Share client data with external parties
- Operate outside business hours (06:00–22:00 ET) without explicit authorization

---

## Data Custody

| Field | Value |
|-------|-------|
| Memory Storage | AWS S3 (us-east-1), encrypted bucket |
| Encryption Standard | AES-256 at rest, TLS 1.3 in transit |
| Access Control | Sarah Chen (full), NovaTech IT Admin role (read-only), Deployment vendor (operational access only) |
| Backup Schedule | Weekly (Sundays, 02:00 ET) |
| Backup Retention | 24 months |
| Escrow Provider | VaultGuard Escrow Services |
| Export Format | AGP Memory Export v0.1 (JSON + attachments) |

---

## Liability Assignment

- **Within scope:** NovaTech Solutions, LLC assumes full liability for Atlas's actions within the defined operational scope.
- **Outside scope (agent error):** Deployment vendor assumes liability if Atlas acts outside scope due to a platform defect. NovaTech assumes liability if scope was misconfigured.
- **Override actions:** The individual who issues an override command assumes personal accountability for the outcomes of that override.

---

## Override and Shutdown

| Function | Authority |
|----------|-----------|
| Override agent decisions | Sarah Chen (CEO), Marcus Webb (CTO) |
| Emergency shutdown | Sarah Chen, Marcus Webb, NovaTech IT Admin on-call |
| Shutdown procedure | Active tasks paused, memory sealed and exported to escrow, integrations disconnected, audit log archived |
| Emergency contact | Sarah Chen: +1-555-0142, Marcus Webb: +1-555-0198 |

**Override latency target:** < 30 seconds from command to effect.

---

## Deed Status

| Field | Value |
|-------|-------|
| Status | ACTIVE |
| Created | 2026-01-10 |
| Activated | 2026-01-15 |
| Last Amended | 2026-02-20 (added Marcus Webb as override authority) |
| Signed By | Sarah Chen, CEO, NovaTech Solutions, LLC |

---

*This example follows the Agent Deed of Trust specification (Pillar 1) of the Agent Governance Protocol v0.1.*
