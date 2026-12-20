# Release roadmap

| Release or workstream | Focus | Status |
| --- | --- | --- |
| **1.1** | Foundational stability, engineering readiness, controlled recovery, and production acceptance | Closed December 7, 2026. All 18 in-scope milestones accepted. |
| **2.0** | Distributed engineering, endpoint and service management, defensive operations, and approved application delivery | Closed December 17 at 12/12 operationally. Original scope 8/13. |
| **2.1** | Integration, optimization and unified notifications | [46/53 passed, 7 open](checkpoints/2026-12-19-release-2.1-follow-up.md). Independent archive and patch checks passed. Time-limited disposition approved. Findings remain under review. |

| **2.0-A** | Endpoint management, IT service management, deployment, and reporting | 8/8 operational and 4/8 original. Included in Release 2.0. |
| **HELIOS** | Service desk, incident triage, and authorized remediation | GLPI foundation operational. Autonomous service management is planned after its foundations pass acceptance. |
| **Herdr Core** | Persistent execution and agent sessions | Isolated pilot passed. Cross-host recovery and scheduler integration remain open. |

Delivery planning tracks engineering effort, critical path, and elapsed duration independently. Release milestones earn credit when their acceptance evidence is verified.

## HELIOS autonomous service desk

Planned Tier 1, Tier 2, and Tier 3 roles will classify and route tickets, retrieve authorized knowledge, collect approved endpoint diagnostics, and propose or execute authorized routine resolutions. The planned lifecycle includes SLA tracking, escalation, incident correlation, problem and change management, customer communication, and independent resolution verification. Human authorization gates apply to privileged actions and production changes. Reviewed outcomes feed runbook, routing, and model improvements.

The planned enterprise simulation laboratory will use fictional banking, diagnostics, and pharmaceutical organizations and datasets. Isolated drills will cover ticket surges, critical outages, security incidents, escalation failures, SLA breaches, workload balancing, and disaster recovery. Benchmarking will compare deterministic, single-agent, and multi-agent workflows against the same synthetic cases. Production and simulation metrics will remain separate.

## Future network expansion

On December 17, the owner moved production VLAN implementation to a future hardware-dependent expansion. Four-host acceptance changed from 12/13 to 12/12. The accepted count stayed at twelve. No credit was awarded for the deferred work and no network cutover took place.

[Operational closure](checkpoints/2026-12-17-operational-closure.md) · [December 16 baseline](checkpoints/2026-12-16-release-2.0.md)
