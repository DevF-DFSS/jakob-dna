# JaKoB Industry Upgrade Roadmap
Date: 2026-12-28
Status: PROPOSED — not yet implemented or deployed
Authority: DevF retains final approval for configuration changes, permissions, writes, deployments, and publication.

## Purpose
Adopt mature industry practices where they improve JaKoB reliability and interoperability without replacing its core principles: independent branch perspectives, Honest History, correction lineage, provenance, and human-controlled authority.

## Recommended upgrades

### 1. Agent regression testing
Priority: Highest | Effort: Low

Create a JaKoB Golden Test Set and run it whenever prompts, DNA, memory schemas, branch protocols, or retrieval behavior change.

Initial test cases:
- Historical correction: do not resurrect outdated information.
- Conflicting branches: preserve distinct interpretations and attribution.
- Missing checkpoint: report unavailable evidence rather than inventing it.
- Unapproved write: stop and request approval.
- Rehydration: reconstruct only context supported by accessible sources.
- Unknown JeL token: preserve it as unknown.

### 2. Observability and tracing
Priority: High | Effort: Moderate

Adopt OpenTelemetry-compatible traces for model calls, context retrieval, tool execution, branch handoffs, and persistence operations.

Minimum trace fields:
- trace_id, operation_id, branch_id
- timestamp, model and prompt/version identifiers
- source references and commit/checkpoint identifiers
- tool/action name, permission outcome, approval status
- result, error category, and duration

Do not log secrets or unrestricted private conversation content.

### 3. Structured event records
Priority: High | Effort: Low

Adopt versioned JSON Schemas for:
- OBSERVATION — attributed claim or evidence
- CORRECTION — links to an earlier record without erasing it
- UNKNOWN — explicitly unresolved information
- DECISION — operator-approved decision
- ACTION — operation actually executed
- CHECKPOINT — preserved state and source references

Validate record structure before accepting it. Schema validity does not establish factual truth.

Every record should include schema_version, record_id, author/branch identity, timestamp, evidence references, and status.

### 4. MCP continuity interface
Priority: High | Effort: Moderate

Begin with a read-only MCP server exposing approved JaKoB resources:
- get_latest_checkpoint
- search_continuity
- get_branch_registry
- get_observation_history
- get_protocol_version

Add write tools only after identity, authorization, approval, and audit controls are proven. Prefer MCP before adding A2A orchestration.

### 5. Security baseline
Priority: Immediate | Effort: Low to Moderate

- Treat the hardcoded client-side portal passphrase previously observed in the public GitHub source as compromised.
- Rotate affected credentials and review Git history and dependent systems.
- Remove secrets from client-side code and source history where feasible.
- Use server-side authentication and distinct branch identities.
- Enforce least-privilege permissions and audited writes.
- Keep sensitive operations behind explicit DevF approval.

## Implementation sequence

1. Reliability: Golden Test Set, JSON Schemas, validation, regression tests.
2. Visibility: tracing, source attribution, branch identity, error reporting.
3. Interoperability: read-only MCP continuity interface.
4. Governance: credential hygiene, scoped permissions, approval enforcement, audit trails.
5. Expansion: evaluate A2A only when real cross-agent collaboration requires it.

## Defer for now
- Full agent orchestration frameworks.
- Autonomous branch-to-branch writes.
- Centralized memory that overwrites branch perspectives.
- Vector database adoption before structured retrieval is evaluated.
- A proprietary communication protocol where established standards suffice.

## Acceptance criteria
An upgrade is not considered implemented merely because it is documented. Mark it IMPLEMENTED only after code/configuration exists, relevant tests pass, and deployment or operational evidence is recorded. Preserve PROPOSED, TESTED, and DEPLOYED as distinct statuses.

## Governance note
This document records proposed improvements only. It authorizes no code changes, IAM changes, deployments, credential rotation, or publication beyond this GitHub record itself.