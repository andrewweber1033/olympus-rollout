![Project OLYMPUS. Intelligent Private Cloud & Autonomous IT Operations Platform. Five computing nodes, three OS families, one primary administrator.](docs/images/olympus-portfolio.png)

# Project OLYMPUS

**Intelligent Private Cloud & Autonomous IT Operations Platform**

OLYMPUS is an enterprise-inspired private platform for application hosting, local AI, engineering automation, and IT operations. One administrator coordinates five nodes across Windows, Linux, and macOS.

| Computing nodes | OS families | Primary administrators |
| :---: | :---: | :---: |
| **5** | **3** | **1** |

[Platform architecture](docs/architecture.md) · [Engineering evidence](docs/engineering-evidence.md) · [Release roadmap](docs/roadmap.md) · [Sanitized examples](examples/ascension)

## Platform at a glance

| Node | Primary role |
| --- | --- |
| **ATHENA** | Central management, scheduling, monitoring, and model routing |
| **TITAN** | GPU inference, high-performance engineering, media, and storage |
| **HERMES** | Linux engineering, troubleshooting, and validation |
| **APOLLO** | Apple-native engineering and ARM64 validation |
| **ATLAS** | Mobile engineering and supplemental failover |

PANTHEON provides monitoring and operational reporting. AEGIS covers defensive security and device management. HELIOS is the planned intelligent service desk. Shared Engineering Intelligence captures validated findings so future work can build on them.

## Engineering highlights

- **Private cloud and GitOps.** Kubernetes hosts workloads and Flux reconciles declared configuration.
- **Local-first execution.** Deterministic checks and local models handle routine work. The dispatcher tracks assignments and outcomes, with administrator escalation for decisions that require it.
- **Recovery acceptance.** Isolated Loki history and Prometheus write-ahead-log recovery passed validation. Production inference failover and offsite recovery have independent acceptance gates.

## Operations view

![Sanitized illustration of OLYMPUS Mission Control with cluster and release views](docs/images/dashboard.png)

*Reconstruction of the dashboard as of December 3, 2026. Figures reflect that checkpoint.*
