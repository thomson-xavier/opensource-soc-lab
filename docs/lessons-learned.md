# Lessons Learned

A reflection on deploying and running an open-source SOC: what worked, what was difficult, what I would do differently, and how the design would need to change at scale.

## 1. Project Summary

I deployed and integrated a SOC for a small organization using only open-source tools, building on a community project and tutorial (see Credits in the main README) and adapting it to the organization's environment. The stack: Wazuh for detection, Shuffle for automation, TheHive and Cortex for case management and enrichment, MISP for threat intelligence, Docker for the case and intel layer, an Azure log ingestion pipeline for cloud visibility, and Uptime Kuma for monitoring the stack.

The aim was to give the organization detection and response capability without commercial licensing costs.

## 2. What Went Well

- **Open-source tools integrate well.** Wazuh, Shuffle, TheHive, Cortex, and MISP are designed to work together, which made an end-to-end alert-to-case pipeline practical.
- **Docker simplified the case and intel layer.** TheHive, Cortex, and MISP could be deployed, upgraded, and rebuilt in a repeatable way.
- **Cloud logs joined the same pipeline.** Bringing Azure logs into Wazuh meant identity events were handled with the same rules, automation, and case process as endpoint events.
- **The stack monitored itself.** Using Uptime Kuma meant failures in the SOC were visible instead of silent.

## 3. Challenges and How They Were Handled

| Challenge | What happened | How it was resolved |
|---|---|---|
| Getting Azure logs into Wazuh | I needed a way to receive Azure logs in Wazuh | Found a connector configuration that could be set up directly on the Wazuh manager |
| Resource usage and performance | Limited host resources caused VM crashes | Upgraded the host machine so it could run multiple virtual machines |
| Azure app registration | Azure was a completely new platform to me | Working through the documentation helped a lot |
| Noisy alerts | A large number of unwanted alerts started to appear | Filtering out the unwanted alerts gave a much clearer view of real incidents |

## 4. Mistakes and Gaps

Being open about gaps shows judgment.

- **No backups.** Automated backups and a tested restore procedure were not implemented. Recovery would have depended on rebuilding from configuration and on the persistent volumes surviving. This was the biggest operational gap, and it would be the first thing fixed in a next version.
- **Monitoring checked availability, not detection.** Uptime Kuma showed that services were reachable, but not that alerts were still flowing end to end. A scheduled canary alert would close this gap.
- **No screenshots, demo videos, or documentation kept.** I built this to learn how a SOC works and how detections are engineered, so I did not capture screenshots, demonstration videos, or documentation along the way. This repository was written afterwards.

## 5. Key Lessons

1. **Plan backups and recovery from day one.** It is much harder to add them later, and the cost of not having them only shows up after a failure.
2. **Silent failure is the biggest risk in a SOC.** A service that is up but not receiving logs looks healthy. Heartbeat checks and end-to-end tests are as important as uptime checks.
3. **Start with a few good detections and tune them.** Too many noisy alerts train analysts to ignore them. Fewer, higher-quality rules are better than broad coverage.
4. **Automate enrichment first, response later.** Automatically gathering context saves analyst time with little risk. Automated containment needs approval steps and careful testing.
5. **Secure the security tools themselves.** Cortex needs Docker access to run analyzers, and the SOC holds sensitive logs and credentials. Access control, secrets handling, and network exposure need the same care as any critical system.
6. **Document as you build.** Documentation written afterwards is slower and less accurate. This repository was written after the fact, and the lack of exported configurations and screenshots is a direct result of not keeping a documented, version-controlled copy of the work.

## 6. What I Would Do Differently

- Keep all configurations (Compose files, Wazuh rules and decoders, Shuffle workflow exports) in a **version-controlled repository** from the start, with secrets excluded
- Implement **automated, encrypted, off-host backups** and test restores regularly
- Build the **canary alert** to prove the whole pipeline works
- Map detections to **MITRE ATT&CK** and track coverage and gaps
- Add **resource and container health monitoring** (CPU, memory, disk, restarts)
- Set up a **test environment** to try rule and workflow changes before production
- Write **runbooks and handover documentation** while building, not after

## 7. How This Would Scale

| Area | Current design | At larger scale |
|---|---|---|
| Wazuh | Single-node indexer | Multi-node manager and indexer cluster |
| TheHive / Cortex / MISP | Single Docker host | Separate hosts, clustered databases, more analyzer capacity |
| Shuffle | Single instance | Dedicated workers and queue handling for higher alert volume |
| Monitoring | Uptime Kuma | Add metrics and dashboards (resource usage, trends) |
| Availability | No high availability | Redundant components, tested failover, backups and disaster recovery |
| Access control | Role-based access | Central identity (SSO), stricter separation of duties, audit logging |

## 8. Skills Gained

- Deploying and integrating SIEM, SOAR, case management, and threat intelligence tools
- Containerized deployment with Docker and Compose
- Cloud log ingestion and Azure / Entra ID security monitoring
- Designing alert-to-case workflows and incident response playbooks
- Operational monitoring and reliability thinking for security infrastructure

## 9. Closing Thoughts

Curiosity is what drives real change, so I plan to keep exploring and building. This project showed me that I can learn complex systems on my own and turn that learning into something that works.
