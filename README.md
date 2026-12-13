# Open-Source SOC: Reference Architecture

A reference architecture for a small-to-mid-size Security Operations Center built from open-source and freely available tools. See the [TheHive version and licensing](#thehive-version-and-licensing) note below. It covers detection, case management, enrichment, automation, threat intelligence, cloud log ingestion, and monitoring of the stack itself.

> **Note:** This repository documents the design and the decisions behind it. It is a generic reference architecture. It contains no data, configurations, or details from any employer.

## Tech Stack

| Layer | Tool | Role |
|---|---|---|
| SIEM / XDR | Wazuh | Log collection, detection rules, alerting, endpoint monitoring |
| Case management | TheHive | Incident cases, tasks, observables, collaboration |
| Enrichment | Cortex | Analyzers and responders (reputation lookups, sandboxing, etc.) |
| Automation / SOAR | Shuffle | Workflow orchestration between all components |
| Threat intelligence | MISP | IOC storage, feeds, sharing, correlation |
| Cloud ingestion | Azure connector | Pulls Azure / Entra ID logs into Wazuh |
| Deployment | Docker | TheHive, Cortex, and MISP run as containers |
| Stack monitoring | Uptime Kuma | Availability checks and heartbeat monitoring |

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        EP[Endpoints / Servers<br/>Wazuh agents]
        AZ[Azure / Entra ID logs]
        NET[Network & other syslog sources]
    end

    AZ --> CON[Azure connector]
    CON --> WM
    EP --> WM
    NET --> WM

    subgraph Detection
        WM[Wazuh Manager<br/>rules + decoders]
        WI[(Wazuh Indexer)]
        WD[Wazuh Dashboard]
        WM --> WI --> WD
    end

    WM -- "alert (webhook / integration)" --> SH

    subgraph Response
        SH[Shuffle SOAR<br/>workflows]
        TH[TheHive<br/>cases & observables]
        CX[Cortex<br/>analyzers / responders]
        MI[MISP<br/>threat intel]
        SH -- create case/alert --> TH
        SH -- IOC lookup --> MI
        TH -- run analyzers --> CX
        CX -- results --> TH
        MI -- IOC match --> SH
    end

    TH --> ANALYST([SOC Analyst])
    SH -- notify --> CH[Email / Chat channel]

    subgraph Monitoring
        UK[Uptime Kuma]
    end
    UK -. HTTP checks .-> WD
    UK -. HTTP checks .-> TH
    UK -. HTTP checks .-> CX
    UK -. HTTP checks .-> MI
    UK -. HTTP checks .-> SH
    CON -. heartbeat push .-> UK
```

## Alert Lifecycle

```mermaid
sequenceDiagram
    participant W as Wazuh
    participant S as Shuffle
    participant M as MISP
    participant T as TheHive
    participant C as Cortex
    participant A as Analyst

    W->>S: Alert above severity threshold
    S->>S: Parse and extract observables (IP, hash, domain, user)
    S->>M: Look up observables
    M-->>S: Match / no match + context
    S->>T: Create alert / case with observables and MISP context
    T->>C: Run analyzers on observables
    C-->>T: Reputation / enrichment reports
    T->>A: Case ready for triage
    A->>T: Investigate, update tasks, close with verdict
```

1. **Detect:** Wazuh evaluates logs against rules and decoders and fires an alert.
2. **Orchestrate:** Shuffle receives the alert, extracts observables, and decides what to do.
3. **Check intel:** Observables are checked against MISP for known indicators.
4. **Open a case:** Shuffle creates a case in TheHive with the enriched context.
5. **Enrich:** Cortex analyzers add reputation and analysis results to the observables.
6. **Triage:** An analyst reviews the case, works through tasks, and closes it with a verdict.

## Azure Log Ingestion

Azure and Entra ID logs are brought into Wazuh so cloud events go through the same detection and response pipeline as endpoint events.

Core sources: Entra ID sign-in and audit logs, Azure Activity logs.

Recommended extension: service principal sign-ins, managed identity sign-ins, and Microsoft Graph activity logs. These help detect token theft and malicious app activity that sign-in and audit logs alone can miss. See [section 2.1 of the Azure doc](docs/azure-log-ingestion.md).

Examples of detections this enables:
- Repeated failed sign-ins followed by a success
- Sign-ins from unusual locations or impossible travel
- Privilege or role changes
- New application consents or service principals

Details on collection methods, authentication, and failure handling are in [docs/azure-log-ingestion.md](docs/azure-log-ingestion.md).

## Deployment Notes

- TheHive, Cortex, and MISP run as Docker containers, with Compose defining services, networks, and volumes.
- Persistent data is kept on named volumes so containers can be rebuilt or upgraded without data loss.
- Image versions should be pinned rather than using `latest`, to avoid breaking compatibility between TheHive and Cortex. The MISP tag in the template is a placeholder to be replaced with a specific release.
- Secrets are kept in `.env` files (not committed) or Docker secrets.
- Cortex needs access to the Docker socket to run analyzers, so it should not be exposed publicly and access to it should be restricted.

## TheHive Version and Licensing

The Docker templates in `docker/` use **TheHive 5.x** from StrangeBee. Unlike TheHive 4, which was open source, TheHive 5 is distributed under StrangeBee's license plans, so this stack is not 100% open source.

- **Community license:** free, but it must be requested on the StrangeBee license portal. StrangeBee describes it as a scaled-down edition for individual, non-production use such as learning, research, and home labs, and it has quotas on users and organizations.
- **Gold and Platinum:** paid plans intended for team and production use.
- **Without a valid license:** from version 5.3, TheHive includes a 14-day trial and then falls back to read-only mode until a license is applied.
- **Cortex** is fully open source and needs no license.

Terms and limits change, so check the current [TheHive license plans](https://docs.strangebee.com/thehive/installation/licenses/about-licenses) and terms before deploying, and choose the plan that fits your use. Teams that need a fully open-source case management tool may want to evaluate alternatives such as DFIR-IRIS (check its license).

## Monitoring the SOC Itself

Uptime Kuma checks that the SOC is alive:

| Check | Type | Purpose |
|---|---|---|
| Wazuh Dashboard / API | HTTP(s) | Detection layer is reachable |
| TheHive, Cortex, MISP, Shuffle | HTTP(s) + keyword | Services are up and responding properly |
| Azure connector | Push / heartbeat | Alerts if log ingestion silently stops |
| TLS certificates | Certificate expiry | Avoid outages from expired certs |

A suggested improvement is a periodic **canary alert** that should travel Wazuh → Shuffle → TheHive, proving the whole pipeline works end to end.

## Design Decisions and Trade-offs

- **Open source over commercial:** no licensing cost and full control, at the price of more maintenance effort.
- **Shuffle as the glue:** keeps integrations in one visible place instead of scattered scripts.
- **Docker for the case/intel layer:** simple upgrades and reproducibility. A single host is a single point of failure.
- **Separate monitoring:** Uptime Kuma ideally runs on a different host so a host failure does not silence the alerts.

## Limitations and Future Improvements

- Single-node deployment; no high availability
- Add automated backups and tested restore procedures
- Define an indexer retention policy from day one, so indices do not grow until the disk fills
- Add the additional Entra ID log sources (service principal sign-ins, Graph activity logs)
- Expand detection coverage and map rules to MITRE ATT&CK
- Add more playbooks (malware, lateral movement, data exfiltration, privilege escalation)
- Add automated tests for detection rules

## Repository Structure

```
opensource-soc-lab/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── architecture.md
│   ├── azure-log-ingestion.md
│   ├── monitoring.md
│   ├── lessons-learned.md
│   └── playbooks/
│       ├── README.md
│       ├── brute-force.md
│       ├── phishing.md
│       └── suspicious-azure-signin.md
└── docker/
    ├── README.md
    ├── docker-compose.yml
    ├── .env.example
    ├── cortex/
    │   └── application.conf
    └── thehive/
        └── application.conf
```

## Documentation

- [Architecture](docs/architecture.md)
- [Azure log ingestion](docs/azure-log-ingestion.md)
- [Monitoring](docs/monitoring.md)
- [Playbooks](docs/playbooks/README.md)
- [Lessons learned](docs/lessons-learned.md)
- [Docker deployment templates](docker/README.md)

## Credits and Attribution

The Docker-based deployment of this stack was based on the community project [BlackPerl-DFIR/SOC-OpenSource](https://github.com/BlackPerl-DFIR/SOC-OpenSource) and its accompanying [YouTube tutorial series](https://www.youtube.com/watch?v=t6PqjLIVgdA&list=PLy-SBx6KOB-efrrug9439Chopi5aFdWup). Credit for that original deployment belongs to its author.

The files in `docker/` are independently written reference templates, not copies of the original project's files.

Tools used: [Wazuh](https://wazuh.com), [TheHive and Cortex](https://strangebee.com), [Shuffle](https://shuffler.io), [MISP](https://www.misp-project.org), [Uptime Kuma](https://github.com/louislam/uptime-kuma). All belong to their respective projects.

## License

MIT (applies to the original documentation and templates in this repository only, not to third-party software or the projects credited above)
