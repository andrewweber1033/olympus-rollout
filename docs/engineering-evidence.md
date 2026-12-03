# Engineering evidence

| Area | December 3, 2026 checkpoint |
| --- | --- |
| Cluster readiness | Five Kubernetes nodes were Ready. |
| Monitoring recovery | Isolated Loki replay matched 3,028 historical entries. Prometheus replay matched results for 59 targets in each verification. |
| Shared knowledge | Independent clients retrieved the same approved handoff and its result. |
| Verification | The tracked batch passed 30 of 30 checks. |
| Release 1.1 | Three of 19 engineering milestones met the documented evidence requirements. |
| Herdr Core | A sandboxed ATHENA smoke test verified deterministic execution and exit reporting. |

Worker evidence, operational checks, and production acceptance have separate criteria. See the [ASCENSION checkpoint](checkpoints/2026-11-29-ascension.md) and [sanitized examples](../examples/ascension).
