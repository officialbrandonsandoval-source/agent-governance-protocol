# Agent Deed of Trust

**Status:** Draft
**Version:** 0.1.0
**Date:** 2026-02-26
**Pillar:** 1 of 4
**License:** CC BY 4.0

---

## Abstract

The Agent Deed of Trust is a formal document establishing the legal identity, ownership, operational scope, and principal hierarchy of a business AI agent. It is the foundational layer of the Agent Governance Protocol — without it, no other pillar can function.

## Motivation

When a business deploys an autonomous agent, that agent begins taking actions: sending communications, making decisions, accessing data, interacting with external systems. Without a formal record of who the agent is, who it serves, and what it is authorized to do, there is no framework for accountability.

The Deed of Trust creates that framework. It makes the agent's identity and authority legible to operators, acquirers, auditors, insurers, and the legal system.

---

## Specification

### 1. Agent Identity

Every governed agent MUST have a unique identity record containing:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_name` | string | Yes | Human-readable name for the agent |
| `agent_id` | UUID | Yes | Unique identifier, immutable after creation |
| `model` | string | Yes | Underlying model identifier (e.g., `claude-opus-4-6`) |
| `version` | semver | Yes | Agent configuration version |
| `deployment_date` | ISO 8601 | Yes | Date the agent was first deployed |
| `deploying_entity` | string | Yes | Organization or individual who deployed the agent |
| `deployment_environment` | string | No | Production, staging, development |

The `agent_id` MUST NOT change across updates, migrations, or transfers. It is the permanent identity of the agent.

### 2. Principal Hierarchy

The Deed of Trust MUST define a principal hierarchy — an ordered list of entities the agent serves, ranked by authority.

```
Principal Hierarchy (highest to lowest):
1. Human Operator (named individual or role)
2. Organization (legal entity)
3. Agent Mission (defined operational objectives)
```

**Rules:**
- A human principal MUST always occupy the highest position in the hierarchy.
- The agent MUST NOT act against the directives of a higher-ranked principal to serve a lower-ranked one.
- If principals conflict, the agent MUST defer to the highest-ranked principal and log the conflict.
- The hierarchy MUST be updatable, but updates MUST be authorized by the current highest-ranked principal.

### 3. Operational Scope

The Deed of Trust MUST define the agent's operational scope in two categories:

**Autonomous actions** — actions the agent may take without human approval:
- Examples: monitoring data sources, generating reports, sending routine notifications

**Authorized actions** — actions requiring explicit human approval before execution:
- Examples: sending external communications, making purchases, modifying configurations, deleting data

**Prohibited actions** — actions the agent MUST NOT take under any circumstances:
- Examples: accessing systems outside its scope, impersonating humans, taking irreversible actions without authorization

The scope MUST be defined in terms specific enough to be auditable. Vague scope definitions (e.g., "the agent may do anything helpful") are non-compliant.

### 4. Data Custody

The Deed of Trust MUST specify:

- **Memory storage location:** Where the agent's accumulated context is stored
- **Access control:** Who can read, modify, or delete agent memory
- **Encryption standard:** Minimum AES-256 for data at rest
- **Backup schedule:** Frequency and retention policy
- **Export format:** Must be vendor-neutral and documented

### 5. Liability Assignment

The Deed of Trust MUST assign liability for agent actions:

- **Within scope:** The deploying entity assumes liability for agent actions within the defined operational scope.
- **Outside scope:** If the agent acts outside its defined scope, liability falls to the party responsible for the scope violation (operator error, vendor defect, or agent malfunction).
- **Override actions:** The entity that issues an override command assumes liability for the outcomes of that override.

### 6. Override and Shutdown

The Deed of Trust MUST define:

- **Override authority:** Who can override agent decisions (minimum: the highest-ranked principal)
- **Shutdown authority:** Who can terminate the agent entirely
- **Shutdown procedure:** What happens to agent memory, active tasks, and integrations upon shutdown
- **Emergency contacts:** Named individuals who can execute emergency shutdown

---

## Deed of Trust Lifecycle

```
DRAFT -> ACTIVE -> AMENDED -> SUPERSEDED
                      |
                      v
                   REVOKED
```

- **DRAFT:** Created but not yet signed by the principal.
- **ACTIVE:** Signed and in effect. The agent is operating under this deed.
- **AMENDED:** Modified with an addendum. Previous versions are retained.
- **SUPERSEDED:** Replaced by a new deed (e.g., during a succession event).
- **REVOKED:** Terminated. The agent MUST cease operations.

All state transitions MUST be logged with timestamps and the identity of the authorizing party.

---

## Examples

See [examples/deed-of-trust-template.md](../examples/deed-of-trust-template.md) for a complete, filled-in example.

## Reference Implementation Notes

A compliant implementation SHOULD:

1. Store the Deed of Trust as a structured document (JSON, YAML, or equivalent) alongside any human-readable version.
2. Validate agent actions against the operational scope at runtime.
3. Maintain an immutable audit log of all scope checks and their outcomes.
4. Expose the principal hierarchy to the agent so it can resolve conflicts autonomously when possible.
5. Provide an API endpoint or CLI command for emergency shutdown.

Operaxon maintains a reference implementation at [operaxon.com/governance](https://operaxon.com/governance).
