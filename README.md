# OLYMPUS

OLYMPUS is a private, multi-cluster home lab for distributed AI, task execution, monitoring, and media continuity.

## Current evidence

- Five physical hosts monitored and five Ready nodes on the primary Kubernetes cluster (latest reported validation, November 29, 2026).
- Twenty of twenty directed pod-network checks passed, covering all ordered pairs of five nodes (5 × 4).
- Cluster DNS validation: 5/5 passed; Prometheus monitoring targets: 59/59 healthy (latest reported results).
- Distributed worker execution: 3/3 passed.
- Controlled read-only task handoff between two separate Kubernetes clusters passed.
- Isolated model endpoint fallback and recovery passed. Production model failover remains unverified.

## Repository scope

Keep reviewed deployment definitions, sanitized runbooks, and acceptance criteria here. Store credentials, host addresses, private inventories, raw logs, backup data, and media metadata outside Git.

## Rollout gates

1. Deploy one approved read-only task entry point with durable results.
2. Verify live AI fallback and automatic handling of an unreachable cluster.
3. Rehearse isolated recovery, including media availability when the primary media host is offline.
4. Connect Flux with a scoped read-only deployment credential and verify reconciliation and rollback.
