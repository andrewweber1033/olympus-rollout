# Platform architecture

ATHENA coordinates engineering and operations through the existing scheduler and persistent queue. Worker nodes execute eligible tasks, and the evidence they produce feeds shared engineering knowledge.

~~~mermaid
flowchart TB
    O["OLYMPUS · Private cloud and IT operations"]
    A["ATHENA · Central management"]
    P["PANTHEON · Observability"]
    G["AEGIS · Security and devices"]
    H["HELIOS · Service desk design"]
    I["Shared Engineering Intelligence"]
    Q["Distributed engineering · Queue, local AI and automation"]
    T["TITAN · GPU and media"]
    L["HERMES · Linux"]
    M["APOLLO · Apple and ARM64"]
    F["ATLAS · Mobile and failover"]
    U["Private apps, media, smart home, creative work and research"]
    O --> A
    A --> P & G & H & Q
    Q --> T & L & M & F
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
| Engineering | Persistent queue, local agents, deterministic checks, and release acceptance |

Validated outcomes inform future assignments, estimates, and recovery procedures. HELIOS is designed for automated intake, triage, authorized remediation, and escalation. Herdr Core is a session-management candidate under evaluation.
