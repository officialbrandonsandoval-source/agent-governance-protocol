# Agent Succession Protocol

**Status:** Draft
**Version:** 0.1.0
**Date:** 2026-02-26
**Pillar:** 2 of 4
**License:** CC BY 4.0

---

## Abstract

The Agent Succession Protocol defines the procedures for transferring, continuing, or terminating a business AI agent when the operating entity changes. It ensures that accumulated agent intelligence is not lost, that accountability transfers cleanly, and that the agent's operational continuity is preserved or deliberately ended.

## Motivation

A business AI agent accumulates context over months or years: competitive intelligence, relationship history, operational patterns, decision rationale. This accumulated memory is a business asset — often one of the most valuable.

Yet there is no standard for what happens to an agent when:
- The business is sold
- The founder dies or becomes incapacitated
- A partnership dissolves
- The business enters bankruptcy
- The operator voluntarily retires the agent

Without a succession protocol, agent memory can be lost, duplicated without authorization, or transferred without proper custody. The Succession Protocol prevents this.

---

## Specification

### 1. Triggering Events

A succession event is triggered by any of the following:

| Event | Description |
|-------|-------------|
| **Acquisition** | The business entity is purchased by another entity |
| **Merger** | The business entity merges with another entity |
| **Death/Incapacitation** | The primary human principal is unable to continue |
| **Dissolution** | The business entity is dissolved (partnership split, shutdown) |
| **Bankruptcy** | The business enters receivership or restructuring |
| **Voluntary Retirement** | The operator chooses to decommission the agent |
| **Vendor Termination** | The agent's deployment vendor ceases operations |

Each triggering event MUST initiate the succession process within 30 days, unless legal proceedings require a different timeline.

### 2. Succession Roles

| Role | Description |
|------|-------------|
| **Outgoing Principal** | The current highest-ranked principal (or their legal representative) |
| **Incoming Principal** | The entity assuming control of the agent |
| **Succession Executor** | The party responsible for executing the transfer (may be either principal, a neutral third party, or the escrow provider) |
| **Escrow Provider** | The custodian of agent memory (see Pillar 4) |

### 3. Transfer Process

The succession process follows a defined sequence:

```
1. TRIGGER EVENT IDENTIFIED
        |
2. SUCCESSION NOTICE ISSUED (to all parties)
        |
3. AGENT ENTERS SUCCESSION MODE
   - Autonomous actions suspended
   - Read-only access to memory
   - Audit log sealed
        |
4. ASSET INVENTORY
   - Agent identity configuration
   - Accumulated memory (full export)
   - Operational integrations inventory
   - Active task list
   - Audit log archive
        |
5. TRANSFER NEGOTIATION
   - What transfers (memory, identity, integrations)
   - What is excluded (per agreement)
   - Retention periods for outgoing principal's data
        |
6. DEED OF TRUST UPDATE
   - New principal hierarchy established
   - Operational scope reviewed and updated
   - New Deed of Trust signed by incoming principal
        |
7. MEMORY TRANSFER
   - Encrypted memory export from escrow
   - Verification by incoming principal
   - Deletion confirmation from outgoing systems
        |
8. AGENT REACTIVATION (or TERMINATION)
   - Agent resumes under new Deed of Trust, OR
   - Agent is permanently terminated and memory archived
```

### 4. Memory Transfer Rights

The default position: **agent memory is the intellectual property of the operating entity (the business), not the deployment vendor.**

In a succession event:
- The outgoing principal MUST have the right to export all agent memory.
- The incoming principal receives memory only as agreed in the transfer negotiation.
- Memory that is excluded from transfer MUST be deleted from agent systems within the agreed retention period.
- The escrow provider MUST maintain a sealed copy until all parties confirm the transfer is complete.

### 5. Identity Continuity

Upon succession:
- The `agent_id` MAY be preserved or retired, at the incoming principal's discretion.
- If the `agent_id` is preserved, the identity history MUST include a record of the succession event.
- If the `agent_id` is retired, a new identity MUST be created and linked to the predecessor for audit purposes.
- The agent's `agent_name` MAY be changed by the incoming principal.

### 6. Contested Successions

If the succession is disputed (e.g., contested acquisition, probate proceedings):
- The agent MUST remain in succession mode (suspended) until the dispute is resolved.
- The escrow provider MUST NOT release memory to any party until legal resolution.
- The sealed audit log MUST be preserved as evidence.

### 7. Vendor Termination

If the deployment vendor ceases operations:
- The vendor MUST provide 90 days notice to all clients with active agents.
- Full memory exports MUST be delivered to clients or their designated escrow provider within 60 days.
- The vendor MUST provide sufficient documentation for clients to redeploy agents on alternative platforms.

---

## Examples

**Example 1: Business Acquisition**

Acme Corp acquires Beta LLC. Beta has an operational agent ("Atlas") under an active Deed of Trust. The succession executor inventories Atlas's memory, integrations, and scope. Acme's legal team reviews the memory contents, negotiates exclusions (personal communications of the outgoing founder are excluded), and signs a new Deed of Trust placing Acme's COO as the primary principal. Atlas is reactivated under the new deed with its accumulated business context intact.

**Example 2: Founder Death**

A sole proprietor dies. Their estate executor triggers the succession protocol. The agent enters succession mode. The executor works with the escrow provider to inventory the agent's memory. The business is sold to a buyer who receives the agent and its memory as part of the acquisition. The outgoing principal's personal data is identified and excluded per the estate's instructions.

---

## Reference Implementation Notes

A compliant implementation SHOULD:

1. Provide a "succession mode" that can be triggered programmatically or via an authorized human action.
2. Generate a complete asset inventory automatically when succession mode is entered.
3. Support encrypted memory export in a documented, vendor-neutral format (e.g., JSON with AES-256 encryption).
4. Maintain an immutable audit trail of all succession actions.
5. Integrate with the Memory Escrow system (Pillar 4) for custody management.

Operaxon maintains a reference implementation at [operaxon.com/governance](https://operaxon.com/governance).
