# KCS Agents — External Agent Systems Research

**Repository:** `Evank253/kcs-agents`  
**Research family:** KCS / MANIFEX external agent architecture  
**Status:** Research collection; not a production implementation.

## Purpose

Preserve independent investigations of external systems that may inform a governed, durable, model-agnostic agent and engineering platform.

This repository currently tracks three distinct research subjects:

1. **Pi Durable** — durable agent execution and recovery.
2. **LongHorizon-Harness** — long-running task orchestration and independent auditing.
3. **Botmonger** — computer-use agents, isolated workspaces, and workflow automation.

They are separate external projects. No integration, shared ownership, or compatibility is implied.

## Research files

- [Pi Durable investigation](research/PI-DURABLE.md)
- [LongHorizon-Harness investigation](research/LONGHORIZON-HARNESS.md)
- [Botmonger investigation](research/BOTMONGER.md)
- [Comparative architecture and proposed integration boundaries](architecture/COMPARISON-AND-INTEGRATION.md)

## Evidence and status rules

Every capability must be classified as one of:

- **Documented:** stated in a primary project source.
- **Observed:** visible in a public demonstration or interface.
- **Independently verified:** reproduced through a controlled test.
- **Proposed:** an idea for our architecture, not an existing capability.
- **Unknown:** not established by available evidence.

A product description or demonstration is not independent verification. Do not mark a feature verified without a reproducible test and retained evidence.

## Preservation rules

- Keep each external project's identity and source lineage separate.
- Do not copy third-party source code into this repository without reviewing its license and provenance.
- Do not overwrite existing research; add dated, attributable updates.
- Do not place credentials, access tokens, private user data, or secrets in this repository.
- No external system receives KHGSI authority by virtue of being integrated.
- Execution capability does not imply evidence, qualification, permission, authorization, or ratification.

## Initial source links

- Pi Durable: https://github.com/earendil-works/pi
- Pi Durable announcement: https://earendil.com/posts/pi-durable/
- LongHorizon-Harness: https://github.com/AMAP-ML/LongHorizon-Harness
- Long-horizon agent survey: https://long-horizon-agents.github.io/
- Botmonger: https://botmonger.com/
- GitHub repository search documentation: https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories

## Current disposition

All three subjects are **research candidates only**. Source-level audits, license review, security review, compatibility tests, and controlled benchmarks remain outstanding.
