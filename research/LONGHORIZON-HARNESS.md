# LongHorizon-Harness — External System Investigation

**Research ID:** KCS-AGENT-LH-001  
**Subject:** AMAP-ML LongHorizon-Harness  
**Category:** Long-horizon task orchestration, context management, verification  
**Status:** Preliminary desk review; source-level audit not completed.

## Identity and primary sources

- Repository: https://github.com/AMAP-ML/LongHorizon-Harness
- Long-horizon agents survey: https://long-horizon-agents.github.io/
- Related research preprint previously identified: https://arxiv.org/abs/2609.19519

Verify the paper's metadata, publication status, authorship, and claims from the primary record before citing quantitative results.

## Research question

Can a harness coordinate multi-step work across fresh contexts, preserve task state, and independently verify results rather than trusting an executor's self-report?

## Preliminary architecture described in prior review

A manager / executor / auditor separation was identified:

- **Manager:** maintains task state, selects or decomposes the next unit of work.
- **Executor:** performs the assigned task.
- **Auditor:** checks the resulting environment and evidence.

A successful audit may permit a checkpoint; a failed audit should lead to bounded recovery or escalation.

This is a conceptual summary from the prior investigation. Confirm the actual repository implementation and terminology before treating it as authoritative.

## Candidate capabilities to inspect

- Fresh-context or multi-round execution.
- Task decomposition and state handoff.
- Manager/executor/auditor role separation.
- Independent result inspection.
- Checkpoint and recovery behavior.
- Agent backend adapters.
- Computer-use or tool integrations.
- Run ledger, logs, and evidence capture.
- Retry limits, escalation, and termination conditions.

## Relevance to MANIFEX

Potentially useful for LHIE-001 (Long-Horizon Intelligence Engine):

1. Long-running project task orchestration.
2. Independent verification of executor claims.
3. Context-reset recovery.
4. Evidence-backed checkpoints.
5. Bounded retries and failure escalation.
6. Model/backend abstraction.

The auditor must inspect actual artifacts, tests, logs, and state. It must not merely ask the executor whether the task succeeded.

## Required source-level audit

1. Trace manager, executor, and auditor implementations.
2. Determine whether roles are technically isolated or merely prompt-level roles.
3. Identify the source of truth for task status and checkpoint acceptance.
4. Inspect whether audit results are reproducible and retained.
5. Inspect retry limits and infinite-loop prevention.
6. Inspect context handoff and state compaction.
7. Inspect tool permissions and execution sandboxing.
8. Identify model adapters and provider-specific assumptions.
9. Review license, dependencies, maintenance, and security disclosures.

## Required benchmark

Use a controlled repository with seeded, non-destructive tasks. Compare:

- Single-context baseline.
- Multi-round harness execution.
- Recovery after deliberate worker interruption.
- Auditor detection of seeded incorrect outputs.
- False acceptance and false rejection rates.
- Token, wall-clock, and tool-call cost.
- Reproducibility across repeated runs.

Report each metric with the exact test conditions. Do not generalize a benchmark result beyond its tested task set.

## Status vocabulary

Track each task as one of: proposed, queued, executing, interrupted, recovered, tested, verified, approved, or ratified. These states must not be collapsed into a single “complete” label.

## Current assessment

**Potential fit:** long-horizon orchestration and independent auditing.  
**Not established:** implementation isolation, benchmark reproducibility, or production reliability.  
**Disposition:** retain as a separate candidate pending source audit and controlled benchmark.
