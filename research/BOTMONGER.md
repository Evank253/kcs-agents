# Botmonger — External System Investigation

**Research ID:** KCS-AGENT-BM-001  
**Subject:** Botmonger  
**Category:** Computer-use agents, browser automation, isolated execution, workflow automation  
**Status:** Preliminary public-information review; implementation and security audit not completed.

## Identity and sources

- Official website: https://botmonger.com/
- Chrome Web Store listing previously identified: https://chromewebstore.google.com/detail/botmonger/aeoagidhapgdcanfpghmljcjdcdkfjne
- Public demonstration previously identified: https://www.youtube.com/watch?v=7fFlr72lJKQ

Confirm the current product state, ownership, availability, privacy terms, permissions, and feature set directly from current primary sources. Prior descriptions may be incomplete or outdated.

## Research question

Can Botmonger provide useful patterns for visible computer-use agents, isolated workspaces, browser automation, repeatable workflows, and model-provider choice?

## Candidate capabilities reported in the prior investigation

The earlier review described or identified the following features for verification:

- Dedicated agent virtual machines or workspaces.
- Bring-your-own-provider-key (BYOK) model configuration.
- Multiple agents and agent-to-agent communication.
- MCP/tool integrations.
- Browser and desktop computer use.
- Workflow recording and replay.
- Scheduled or webhook-triggered tasks.
- Connected application integrations.
- Activity visibility and review.
- Conversation branching or separate workstreams.
- Vault-like information organization.
- Generated user interfaces.

Do not treat this list as a verified product specification. For every feature, record the exact source, date checked, and whether it was documented, observed, or independently tested.

## Security and privacy review

The prior review noted broad browser-extension permissions, including debugger, tabs, tab groups, storage, native messaging, scripting, and alarms. Recheck the live manifest and current store disclosure before relying on that list.

Required review areas:

1. Browser profile and cookie isolation.
2. VM lifecycle, tenant isolation, and persistence.
3. Secret storage, key handling, and log redaction.
4. Browser debugger and page-content access.
5. Network egress and domain allowlists.
6. Filesystem and clipboard access.
7. Native messaging host behavior.
8. Human stop/pause controls.
9. Action confirmation for consequential operations.
10. Audit-log integrity and retention.
11. Data collection, sharing, deletion, and retention policies.
12. Vendor security disclosures and incident history.

A permission is an exposure boundary, not proof of malicious behavior. Conversely, a visible demonstration is not proof of secure isolation.

## Potential architectural value

If verified, useful design patterns may include:

- Human-visible computer use.
- Isolated agent workspaces.
- Recorded workflows with explicit preconditions.
- Replay guarded by current-state checks.
- Provider/model configuration separated from orchestration.
- Clear operator controls and action history.

## Required controlled tests

Only use owned test accounts, test data, and systems for which authorization is explicit.

- Verify that one agent cannot read another agent's workspace.
- Verify that browser cookies and credentials are not shared unexpectedly.
- Verify that recorded workflows stop when page state or target identity changes.
- Verify that high-impact actions require explicit approval.
- Verify that an operator can stop execution promptly.
- Verify that secrets are not exposed in screenshots, traces, or logs.
- Verify that audit records identify actor, action, target, time, and outcome.

## Integration boundary

Botmonger is an external candidate, not a trusted authority. Any computer-use integration into MUCE must be mediated by KHGSI authorization, isolated execution, and KCN evidence capture. Recorded workflows must not bypass permission checks on replay.

## Current assessment

**Potential fit:** computer-use and workflow-automation patterns.  
**Not established:** current feature availability, VM isolation guarantees, security posture, or API/integration compatibility.  
**Disposition:** research only pending vendor documentation, permission review, and controlled tests.
