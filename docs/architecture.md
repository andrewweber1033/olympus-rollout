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
| Engineering | Persistent queue, Temporal workflows, native deployment adapters, local inference, and independent acceptance |
| Administration | Encrypted, scoped cross-platform administration. Release 1.1 verified all 20 directed routes |
| Endpoint inventory | Scheduled osquery collection across Windows, Linux, and macOS. Ansible supports agentless software delivery and read-only patch planning |
| IT service management | GLPI on HERMES with persistent system startup, application roles, asset records, and a profile-scoped knowledge base |
| Defensive validation | AEGIS defensive operations, CERBERUS isolated fixtures, YARA, and Wazuh lab tests |

## Release 2.0 integrations

Scheduled inventory reaches GLPI and has populated the five managed computer records with native hardware and software relationships. Inventory coverage differs by platform. Centralized patch execution, mobile device enrollment, and production ticket routing are separate work. Endpoint Central was deferred pending suitable isolated Windows infrastructure.

The scheduler retains completed assignments and checks approved operations before dispatch. Qualified work can run through Temporal with bounded retries and duplicate prevention. Host-first deployment uses Ansible or a native adapter where a workflow binding still needs qualification.

YARA passed benign positive and negative fixtures. Wazuh manager and agent components were tested in isolation, including alert correlation for a synthetic endpoint event. ARGUS is planned as an isolated Kali VM on ATHENA. Its QEMU runtime and offline snapshot tooling passed local validation. The guest was held at the checkpoint.

OpenTubeX playback and private media access have bounded test evidence. Shared library migration and device pairing are tracked separately. Local GPU and creative tooling are available for selected workflows. MNEMOSYNE, HEPHAESTUS, DIONYSUS, THEMIS, and ORACLE remain planned capabilities.

See the [December 7 checkpoint](checkpoints/2026-12-07-release-2.0.md) for the status of each capability and the [roadmap](roadmap.md) for HELIOS.
