# Architecture

This document describes the design of the open-source SOC: its components, how they connect, how data flows through them, and the reasoning behind the main decisions.


## 1. Goals

- Provide detection, investigation, and response capability using only open-source tools
- Bring cloud (Azure / Entra ID) and endpoint telemetry into one pipeline
- Reduce manual analyst work through automated enrichment
- Keep the stack observable, so failures in the SOC itself are noticed

## 2. Component Overview

| Component | Role | Deployment |
|---|---|---|
| **Wazuh** (manager, indexer, dashboard) | Log collection, decoding, rule-based detection, alerting, dashboards | Single node / bare metal] |
| **Shuffle** | SOAR: receives alerts and orchestrates the response workflow | Bare metal |
| **TheHive** | Case management: alerts, cases, tasks, observables | Docker |
| **Cortex** | Runs analyzers (enrichment) and responders (actions) on observables | Docker |
| **MISP** | Threat intelligence platform: IOCs, feeds, correlation | Docker |
| **Azure connector** | Pulls Azure / Entra ID logs and forwards them to Wazuh | Script |
| **Uptime Kuma** | Availability and heartbeat monitoring of the stack | Bare metal |

## 3. Logical Architecture

```mermaid
flowchart TB
    subgraph Sources["Log Sources"]
        EP[Endpoints and servers<br/>Wazuh agents]
        AZ[Azure / Entra ID]
        OT[Other syslog sources]
    end

    AZ --> CON[Azure connector]

    subgraph Detection["Detection Layer"]
        WM[Wazuh Manager]
        WI[(Wazuh Indexer)]
        WD[Wazuh Dashboard]
    end

    EP --> WM
    OT --> WM
    CON --> WM
    WM --> WI
    WI --> WD

    subgraph Response["Response Layer"]
        SH[Shuffle]
        TH[TheHive]
        CX[Cortex]
        MI[MISP]
    end

    WM -->|alert| SH
    SH -->|IOC lookup| MI
    SH -->|create alert / case| TH
    TH -->|run analyzers| CX
    CX -->|reports| TH

    TH --> AN([SOC analyst])

    subgraph Ops["Operations"]
        UK[Uptime Kuma]
    end

    UK -.->|checks| WD
    UK -.->|checks| SH
    UK -.->|checks| TH
    UK -.->|checks| CX
    UK -.->|checks| MI
    CON -.->|heartbeat| UK
```

## 4. Data Flow

### 4.1 Ingestion
1. **Endpoints and servers** run the Wazuh agent and send events to the Wazuh manager.
2. **Azure logs** (Entra ID sign-ins, audit logs, activity logs) from log analytics workspace app are collected by the Azure connector, which delivers them to Wazuh.
3. **Other sources** send syslog directly to the manager where supported.

### 4.2 Detection
1. The Wazuh manager decodes incoming events and evaluates them against rules, both default and custom.
2. Matching events produce alerts, which are stored in the Wazuh indexer and shown in the dashboard.
3. Alerts above a defined severity threshold are forwarded to Shuffle as webhook.

### 4.3 Orchestration and Response
1. Shuffle receives the alert and extracts observables (IP addresses, domains, file hashes, usernames).
2. Observables are checked against MISP for known indicators.
3. Shuffle creates an alert or case in TheHive with the original event and the MISP context attached.
4. TheHive triggers Cortex analyzers (VT, AbuseIPdb, OTX) on the observables.
5. Analyzer reports are attached to the case.
6. An analyst triages the case, completes tasks, and closes it with a verdict.

## 5. Deployment Design

### 5.1 Container layer
- TheHive, Cortex, and MISP run as Docker containers defined in Compose files.
- Image versions are pinned to avoid compatibility breaks between TheHive and Cortex.
- Persistent data lives on named volumes or bind mounts, separate from the containers.
- Secrets are kept in environment files or Docker secrets and are not stored in the repository.

### 5.2 Host layout
### 5.2 Host layout

| Host | Components | Notes |
|---|---|---|
| Host 1 | Wazuh manager, indexer, dashboard | Single node |
| Host 2 | TheHive, Cortex, MISP | Docker Compose |
| Host 3 | Shuffle | Docker |
| Host 4 | Uptime Kuma | Separate from the main stack |

### 5.3 Data storage

| Data | Stored in |
|---|---|
| Wazuh alerts and archives | Wazuh indexer |
| Cases, alerts, observables | TheHive database |
| Analyzer job results | Cortex storage  |
| IOCs, events, feeds | MISP database |
| Monitor history | Uptime Kuma |

## 6. Network and Access Design

Design principles followed or recommended:
- Management interfaces are not exposed to the public internet.
- Cortex has access to the Docker socket to run analyzers, so access to Cortex is tightly restricted.
- Services communicate over an internal network, and only the required ports are open between components.
- TLS is used on web interfaces and between components where possible.
- Role-based access control is applied in TheHive, Wazuh, and MISP so analysts have only the access they need.

## 7. Monitoring and Resilience

- **Uptime Kuma** checks the web interfaces and APIs of each component, using keyword checks where possible so a service that is "up but broken" is detected.
- **Heartbeat monitoring** covers the Azure connector, so a silent stop in log ingestion triggers an alert.
- **TLS certificate expiry** is monitored.
- Ideally, Uptime Kuma runs on a separate host from the SOC stack so a host failure does not silence the alerts.
- **Canary alert (recommended):** a scheduled test event that should flow Wazuh → Shuffle → TheHive, confirming the full pipeline works end to end.

## 8. Design Decisions and Trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Open-source stack | No licensing cost, full control, flexible integrations | More maintenance and integration effort |
| Shuffle as the integration layer | Workflows are visible and editable in one place | Another component to maintain and monitor |
| Docker for TheHive, Cortex, MISP | Easy upgrades, reproducible deployments | Needs careful volume, version, and resource management |
| Cortex for enrichment | Reusable analyzers, results attached directly to cases | Requires Docker socket access, which must be secured |
| Dedicated Azure connector | Brings cloud identity events into the same pipeline | Needs its own monitoring because failures can be silent |
| Uptime Kuma for monitoring | Lightweight and simple to run | Checks availability only; needs canary alerts to prove detection works |

## 9. Limitations and Future Work

- Single node indexer
- No automated tests for detection rules
- Backup and restore process should be formalized and tested
- Detection coverage should be mapped to MITRE ATT&CK
- More playbooks and automated response actions can be added
- Scaling beyond a small environment would require separating components across hosts and clustering the indexer and database layers
