# Comparative Architecture and Integration Boundaries

**Research ID:** KCS-AGENT-ARCH-001  
**Status:** Proposed architecture; no integrations implemented.

## 1. Distinct problem domains

| Research subject | Primary problem under investigation | Candidate role |
|---|---|---|
| Pi Durable | How execution state survives interruption | Durable execution substrate |
| LongHorizon-Harness | How complex work continues across contexts and is checked | Task orchestration and auditing |
| Botmonger | How agents operate browsers, desktops, and connected services | Computer-use/workflow layer |
| FMCS | How knowledge and project context persist and are reconstructed | Memory and continuity layer |
| KHGSI | Who may authorize what, under which scope and policy | Governance authority |
| KCN | How evidence, artifacts, and lineage are preserved | Evidence/data layer |
| MANIFEX | How engineering work is discovered, reconstructed, built, and verified | Engineering intelligence |
| MUCE | How authorized creation workflows are coordinated | Universal creation engine |
| REDS | How research artifacts and evidence are preserved and distributed | Research preservation |

These are conceptual boundaries. They do not imply that the external products already interoperate.

## 2. Proposed high-level arrangement

```text
                    KHGSI
             HUMAN GOVERNANCE
                     |
                     v
                  MANIFEX
          ENGINEERING INTELLIGENCE
                     |
                     v
                   MUCE
           CREATION ORCHESTRATION
                     |
          +----------+----------+
          |          |          |
          v          v          v
       FMCS       LHIE-001    CUE-001
      MEMORY     LONG-HORIZON COMPUTER USE
          |          |          |
          |       +--+--+       |
          |       |     |       |
          |       v     v       v
          |   PI DURABLE  LONGHORIZON  BOTMONGER
          |   CANDIDATE   CANDIDATE   CANDIDATE
          |       |          |          |
          +-------+----------+----------+
                     |
                     v
                KCN DATA LAYER
          ARTIFACTS / EVIDENCE / LINEAGE
                     |
                     v
                    REDS
```

The diagram is a proposed research model, not a deployed system. The candidate products should remain replaceable adapters, not architectural authorities.

## 3. Non-negotiable boundaries

- Capability is not evidence.
- Evidence is not qualification.
- Qualification is not permission.
- Permission is not authorization.
- Authorization is not ratification.
- NOT_MEASURED is not PASS.
- Fail closed when required authorization or evidence is absent.
- Human authorization must be explicit, scoped, attributable, and revocable.
- A model or agent cannot grant itself authority.
- A tool's success response is not independent verification.
- Replay must re-check current preconditions and permissions.
- Preserve original artifacts and provenance; create derived copies for analysis.
- Keep external research lineages separate until compatibility and licensing are established.

## 4. Suggested state model

Use explicit states rather than a generic completed flag:

`PROPOSED → QUEUED → AUTHORIZED → EXECUTING → TESTED → VERIFIED → APPROVED → RATIFIED`

Additional interruption paths:

- `INTERRUPTED`
- `RECOVERY_REQUIRED`
- `RECOVERED`
- `REJECTED`
- `REVOKED`
- `NOT_MEASURED`

Only the authorized human/governance process may produce approval or ratification states. A system may report test and verification evidence, but it cannot self-ratify.

## 5. Integration evaluation matrix

| Requirement | Pi Durable | LongHorizon | Botmonger |
|---|---|---|---|
| Persistent execution | Investigate | Investigate | Investigate |
| Multi-step orchestration | Secondary | Core candidate | Candidate |
| Independent audit | Additional layer required | Core candidate | Additional layer required |
| Browser/desktop use | Adapter-dependent | Tool-dependent | Core candidate |
| Isolated workspaces | Verify | Verify | Verify |
| Human authorization gates | External requirement | External requirement | External requirement |
| Evidence lineage | KCN integration required | KCN integration required | KCN integration required |
| FMCS memory integration | External adapter | External adapter | External adapter |

“Core candidate” means the product is being investigated for that role, not that the feature has been independently verified.

## 6. Evaluation gates before adoption

1. Identity and provenance confirmed.
2. License and redistribution terms reviewed.
3. Source and dependency audit completed where source is available.
4. Threat model and permission boundaries documented.
5. Controlled functional tests reproduced.
6. Failure and recovery behavior measured.
7. Data handling and secret handling reviewed.
8. Integration contract written.
9. Human authorization boundary tested.
10. Evidence and rollback plan approved.

## 7. Decision record

**Current decision:** Research only. Do not merge third-party code or grant external agents privileged access.

**Next step:** Conduct separate source-level audits and controlled benchmarks for each candidate. Compare measured results against the requirements above, then decide whether to adopt, adapt, or reject each component.
