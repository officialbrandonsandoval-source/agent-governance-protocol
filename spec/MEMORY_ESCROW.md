# Agent Memory Escrow

**Status:** Draft
**Version:** 0.1.0
**Date:** 2026-02-26
**Pillar:** 4 of 4
**License:** CC BY 4.0

---

## Abstract

Agent Memory Escrow defines a secure custodial framework for the preservation, portability, and protection of business AI agent memory. It ensures that accumulated agent intelligence survives vendor changes, business transitions, and operational disruptions.

## Motivation

A business AI agent's memory — its accumulated context, competitive intelligence, relationship history, and operational learning — is a business asset. In many cases, it is among the most valuable assets the business owns.

Today, this memory is typically locked inside a vendor's infrastructure. If the vendor relationship ends, if the vendor shuts down, or if the business is sold, that memory may be lost. This creates an unacceptable dependency.

Memory Escrow eliminates this dependency by establishing custody, portability, and access control standards for agent memory independent of any single vendor.

---

## Specification

### 1. Definitions

| Term | Definition |
|------|-----------|
| **Agent Memory** | The accumulated context, learned patterns, relationship history, decision logs, and operational knowledge stored by or on behalf of a business AI agent |
| **Memory Owner** | The entity that owns the agent memory (default: the business operator, not the vendor) |
| **Escrow Provider** | A custodian that stores and manages agent memory backups independent of the deployment vendor |
| **Memory Export** | A complete, structured copy of agent memory in a vendor-neutral format |
| **Memory Seal** | A cryptographic snapshot of memory state at a point in time, used for integrity verification |

### 2. Ownership

**Default rule:** Agent memory is the intellectual property of the business operator, not the deployment vendor.

This means:
- The vendor MUST NOT claim ownership of agent memory generated on behalf of a client.
- The vendor MUST NOT use client agent memory to train models, improve services, or benefit other clients without explicit written consent.
- The vendor MUST provide memory export capability on request.
- The vendor MUST delete client memory from its systems upon termination of the relationship, after providing the export.

### 3. Escrow Requirements

An escrow arrangement MUST include:

| Requirement | Description |
|-------------|-------------|
| **Independence** | The escrow provider MUST be independent of the deployment vendor |
| **Encryption** | Memory MUST be encrypted at rest (minimum AES-256) and in transit (minimum TLS 1.3) |
| **Key custody** | The memory owner holds the encryption key, not the escrow provider |
| **Backup frequency** | Minimum weekly; configurable by the memory owner |
| **Retention period** | Minimum 12 months after relationship termination |
| **Export format** | Vendor-neutral, documented format (see Section 5) |
| **Access logging** | All access to escrowed memory MUST be logged |
| **Geographic compliance** | Storage location MUST comply with applicable data residency requirements |

### 4. Backup Protocol

```
AGENT RUNTIME
     |
     | (scheduled or triggered)
     v
MEMORY SNAPSHOT
     |
     | (encrypted with owner's key)
     v
ENCRYPTED EXPORT
     |
     +-----> ESCROW PROVIDER (primary)
     |
     +-----> MEMORY OWNER (optional local copy)
```

Each backup MUST include:
- A memory seal (cryptographic hash of the memory state)
- Timestamp (ISO 8601)
- Agent identity (`agent_id`, `version`)
- Format version identifier
- Integrity verification data

The escrow provider MUST verify the integrity of each backup upon receipt.

### 5. Export Format

The memory export format MUST be:

- **Vendor-neutral:** Not dependent on any specific runtime, model, or platform
- **Self-describing:** Includes schema documentation within the export
- **Versioned:** Includes a format version identifier for forward compatibility
- **Structured:** Uses a standard serialization format (JSON recommended, with binary attachments as separate files)

**Minimum export contents:**

| Component | Description |
|-----------|-------------|
| `metadata.json` | Agent identity, export date, format version, memory seal |
| `memory/` | Core memory contents in structured format |
| `audit/` | Action logs and decision records |
| `config/` | Agent configuration and operational scope |
| `schema.json` | Schema documentation for all exported data |

### 6. Access Control

Access to escrowed memory is controlled by the memory owner:

- The escrow provider MUST NOT access memory contents without the owner's encryption key.
- The escrow provider MUST honor release requests only from authorized parties (as defined in the Deed of Trust or succession documentation).
- In a succession event, the escrow provider follows the Succession Protocol (Pillar 2).
- In a legal dispute, the escrow provider MUST preserve memory and comply with valid legal orders.

### 7. Escrow Termination

When the escrow arrangement ends:

- The memory owner receives a final export.
- The escrow provider retains an encrypted copy for the agreed retention period.
- After the retention period, the escrow provider permanently deletes all copies and provides a deletion certificate.

---

## Examples

**Example: Standard Escrow Setup**

NovaTech deploys an agent ("Orion") through Operaxon. NovaTech contracts with an independent escrow provider. Weekly encrypted backups are transmitted to the escrow provider. NovaTech holds the encryption key. When NovaTech later switches to a different agent platform, the escrow provider delivers the full memory export to NovaTech, who imports it into the new platform. Operaxon deletes NovaTech's memory from its systems within 30 days.

**Example: Vendor Shutdown**

A deployment vendor announces it is ceasing operations. Per vendor termination requirements (Pillar 2, Section 7), the vendor provides 90 days notice. Clients who have escrow arrangements already have up-to-date backups. Clients without escrow receive a final memory export directly from the vendor within 60 days. The escrow provider continues to hold backups for its clients regardless of the vendor's status.

---

## Reference Implementation Notes

A compliant implementation SHOULD:

1. Automate the backup protocol with configurable scheduling.
2. Provide a CLI or API for on-demand memory export.
3. Implement integrity verification using SHA-256 or stronger hashing.
4. Support pluggable escrow providers (S3-compatible storage, dedicated custodians, etc.).
5. Generate a chain-of-custody log for all memory transfers.
6. Provide import tooling that can ingest exports from other compliant platforms.

Operaxon maintains a reference implementation at [operaxon.com/governance](https://operaxon.com/governance).
