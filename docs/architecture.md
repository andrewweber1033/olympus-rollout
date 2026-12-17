# Platform architecture

ATHENA coordinates engineering and operations through the existing scheduler and persistent queue. Worker nodes execute eligible tasks, and the evidence they produce feeds shared engineering knowledge.

~~~mermaid
flowchart TB
    O["OLYMPUS · Private cloud and IT operations"]
    A["ATHENA · Central management"]
    P["PANTHEON · Observability"]
    G["AEGIS · Security and devices"]
    H["HELIOS · GLPI foundation and planned AI service desk"]
    I["Shared Engineering Intelligence"]
    Q["Distributed engineering · Queue, local AI and automation"]
    T["TITAN · offline"]
    L["HERMES · Linux"]
    M["APOLLO · Apple and ARM64"]
    F["ATLAS · Mobile and failover"]
    U["Private apps, media, smart home, creative work and research"]
    O --> A
    A --> P & G & H & Q
    Q --> L & M & F
    Q -. deferred .-> T
    T & L & M & F --> U
    Q -. Verified evidence .-> I
    I -. Reusable knowledge .-> A
~~~

| Layer | Technology or responsibility |
| --- | --- |
| Compute | Windows, Linux, macOS, and dedicated GPU capacity |
| Platform | Kubernetes workloads and Flux reconciliation |
| Local AI | Ollama inference, LiteLLM routing, and Open WebUI |
| Observability | Prometheus metrics, Loki logs, and Grafana dashboards |
| Engineering | Persistent queue, Temporal workflows, native deployment adapters, local inference, and independent acceptance |
| Administration | Encrypted, scoped cross-platform administration. Release 1.1 verified all 20 directed routes |
| Endpoint inventory | Scheduled osquery collection across Windows, Linux, and macOS. Ansible supports agentless software delivery and read-only patch planning |
| IT service management | GLPI on HERMES with persistent system startup, application roles, asset records, and a profile-scoped knowledge base |
| Defensive validation | AEGIS defensive operations, CERBERUS isolated fixtures, YARA, and Wazuh lab tests |

## Release 2.0 integrations

Four physical hosts participate in the operational release. The fifth asset remains in the original registry. Signed desktop policies, supervised maintenance, incident handling and scoped vulnerability assessments have acceptance evidence for the four-host group.

ARGUS is a separate virtual laboratory with a tested recovery snapshot. It has no production Kubernetes or Tailscale membership. Native vulnerability feed recovery remains an independent workstream.

[December 16 verification and milestone register](checkpoints/2026-12-16-release-2.0.md) · [Release roadmap](roadmap.md)

## Release 2.1 notification architecture

Authenticated event senders use a primary and standby controller over the private overlay. Local event queues, duplicate suppression and quiet hours limit repeated alerts. Device feedback and restoration are separate from transport delivery. Production VLANs are deferred.

[Operational closure](checkpoints/2026-12-17-operational-closure.md)

## Local AI access

A loopback listener on each desktop forwards requests over the private overlay to a TLS gateway that verifies the household certificate chain. Open WebUI keeps account authentication enabled. LiteLLM routes inference to local hardware. A separate read-only operations model retrieves scoped observations and records receipts. Only deterministic background workers can start approved failed services within retry limits.
