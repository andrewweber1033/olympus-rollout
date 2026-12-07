# Engineering evidence

## December 7, 2026

[Release 1.1 closeout and Release 2.0 checkpoint](checkpoints/2026-12-07-release-2.0.md)

Release 1.1 closed at **18/18 accepted**. Final GitOps verification recorded **20/20 directed administration routes**. The signed-in production AI fallback canary restored the original provider configuration in **13.6 seconds**. The elapsed time applies to that provider rollback under the verified test conditions.

Release 2.0 evidence includes five independently reviewed endpoint reports, 13 independently verified native package deployments in the tracked batch, a persistent GLPI service, and controlled Wazuh correlation. These receipts support delivery and integration separately from the milestone registry.

## December 3, 2026 historical checkpoint

| Area | December 3, 2026 checkpoint |
| --- | --- |
| Cluster readiness | Five Kubernetes nodes were Ready. |
| Monitoring recovery | Isolated Loki replay matched 3,028 historical entries. Prometheus replay matched results for 59 targets in each verification. |
| Shared knowledge | Independent clients retrieved the same approved handoff and its result. |
| Verification | The tracked batch passed 30 of 30 checks. |
| Release 1.1 | Three of 19 engineering milestones met the documented evidence requirements. |
| Herdr Core | A sandboxed ATHENA smoke test verified deterministic execution and exit reporting. |

Worker evidence, operational checks, and production acceptance have separate criteria. See the [ASCENSION checkpoint](checkpoints/2026-11-29-ascension.md) and [sanitized examples](../examples/ascension).
