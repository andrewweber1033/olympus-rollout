![Project OLYMPUS. Intelligent Private Cloud & Autonomous IT Operations Platform. Five computing nodes, three OS families, one primary administrator.](docs/images/olympus-portfolio.png)

# Project OLYMPUS

**Intelligent Private Cloud & Autonomous IT Operations Platform**

OLYMPUS is an enterprise-inspired private platform for application hosting, local AI, engineering automation, and IT operations. One administrator coordinates five nodes across Windows, Linux, and macOS.

| Computing nodes | OS families | Primary administrators |
| :---: | :---: | :---: |
| **5** | **3** | **1** |

[Public portfolio](https://andrewweber1033.github.io/olympus-rollout/) · [Platform architecture](docs/architecture.md) · [Engineering evidence](docs/engineering-evidence.md) · [Release roadmap](docs/roadmap.md)

## Release status

[December 7, 2026 engineering checkpoint](docs/checkpoints/2026-12-07-release-2.0.md), captured at 10:35:15 AM EST.

| Scope | Formally accepted | Completion |
| --- | ---: | ---: |
| Release 1.1 | 18/18 | 100% |
| Release 2.0 | 1/13 | 7.69% |
| Release 2.0-A, included in Release 2.0 | 1/8 | 12.50% |
| Overall approved roadmap | 19/31 | 61.29% |

Release 1.1 is closed. Release 2.0 is underway, with scheduled endpoint inventory on all five hosts and 13 independently verified native package deployments in the tracked batch.

## Platform at a glance

| Node | Primary role |
| --- | --- |
| **ATHENA** | Central management, scheduling, monitoring, and model routing |
| **TITAN** | GPU inference, high-performance engineering, media, and storage |
| **HERMES** | Linux engineering, troubleshooting, and validation |
| **APOLLO** | Apple-native engineering and ARM64 validation |
| **ATLAS** | Mobile engineering and supplemental failover |

PANTHEON provides monitoring and operational reporting through Mission Control. AEGIS covers defensive security and device management. GLPI supplies the private service desk foundation for HELIOS. Shared Engineering Intelligence retains validated findings and reusable procedures.

## Engineering highlights

- **Private cloud and GitOps.** Kubernetes hosts workloads, Flux reconciles declared configuration, and 20 of 20 directed administration routes passed scoped authentication checks.
- **Local-first execution.** Ollama and GPU-backed workers supply private inference. LiteLLM routes providers. Temporal and native deployment adapters record execution, bounded retries, duplicate prevention, and independent verification.
- **Recovery evidence.** Isolated Loki history and Prometheus write-ahead-log restores passed. A controlled signed-in production AI failover canary restored the original provider in **13.6 seconds**. Broader recovery scenarios have separate acceptance criteria.
- **Endpoint and service operations.** osquery reports from five hosts. GLPI starts as a system service on HERMES and holds all five asset records. Synthetic ticket creation and duplicate prevention passed. Production ticket routing and knowledge-access verification remain underway.

## Operations view

![Sanitized illustration of OLYMPUS Mission Control with cluster and release views](docs/images/dashboard.png)

*Reconstruction of the dashboard as of December 3, 2026. Figures reflect that checkpoint.*
