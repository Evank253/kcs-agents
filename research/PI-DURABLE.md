# Pi Durable — External System Investigation

**Research ID:** KCS-AGENT-PI-001  
**Subject:** Pi Durable / `@earendil-works/pi-durable`  
**Category:** Durable agent runtime, persistent execution, recovery  
**Status:** Preliminary desk review; source-level audit not completed.

## Identity and primary sources

- Repository: https://github.com/earendil-works/pi
- Project announcement: https://earendil.com/posts/pi-durable/
- Cloudflare deployment article: https://earendil.com/posts/pi-durable-on-cloudflare/

Confirm the current package name, repository structure, license, release state, and supported deployment targets directly from the repository before implementation decisions.

## Research question

Can Pi Durable provide a reusable execution substrate for long-running agent work while leaving governance, evidence lineage, artifact management, and human authorization to MANIFEX/KHGSI/KCN?

## Preliminary capability map

The earlier investigation identified these areas for source verification:

- Persistent agent sessions and task state.
- Recovery after process interruption.
- Durable tool-call execution semantics.
- Task and conversation organization.
- Checkpointing and state reconstruction.
- Extension and tool interfaces.
- Event streaming and connected clients.
- Document or structured state persistence.
- Concurrent agent or conversation execution.
- Optional Cloudflare Durable Objects deployment pattern.

These are investigation targets, not independently reproduced findings.

## Potential architectural value

If verified, durable execution could reduce loss of in-flight work when a worker or process restarts. A durable runtime may be useful beneath MUCE/LHIE, provided it exposes enough control to enforce authorization before side effects and to record results in KCN.

## Required source-level audit

1. Map repository packages, modules, and runtime entry points.
2. Identify persistence backend, schema, migrations, and transaction boundaries.
3. Trace task lifecycle from creation through completion, interruption, and recovery.
4. Determine exactly-once, at-least-once, or best-effort semantics for tool execution.
5. Inspect retry behavior and idempotency requirements.
6. Inspect checkpoint consistency and crash windows.
7. Inspect extension loading, trust boundaries, and permissions.
8. Review network, filesystem, process, and secret access.
9. Identify concurrency controls, locking, and race conditions.
10. Review license, dependencies, release history, and maintenance activity.

## Required controlled tests

- Kill and restart a worker during a read-only task.
- Interrupt a task before and after a tool result is persisted.
- Test duplicate delivery and retry behavior using a harmless idempotent test tool.
- Test concurrent tasks sharing and not sharing state.
- Test recovery from malformed or incomplete state.
- Verify that unauthorized side effects are blocked by an external authorization gate.

No test should use third-party accounts or systems without explicit authorization.

## Integration boundary

Pi Durable, if adopted, is an execution/persistence component only. It does not become the source of truth for:

- KHGSI governance or human authorization.
- KCN evidence and artifact lineage.
- MANIFEX project qualification or verification.
- FMCS semantic, episodic, procedural, or strategic memory.

## Current assessment

**Potential fit:** durable execution substrate.  
**Not established:** production suitability, security posture, complete recovery guarantees, or compatibility with MANIFEX.  
**Disposition:** retain as a separate candidate pending source audit and reproducible tests.
