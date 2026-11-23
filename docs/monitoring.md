# Monitoring the SOC

A SOC that fails silently is worse than no SOC, because everyone assumes it is watching. This document describes how the SOC stack itself is monitored using **Uptime Kuma**, what is checked, what happens when an alert fires, and what is still missing.


## 1. Goals

- Know quickly when any SOC component is down or unhealthy
- Detect silent failures, such as log ingestion stopping while every service still looks "up"
- Give the on-call person a clear first step for each alert

## 2. Tool

**Uptime Kuma** is a lightweight, self-hosted monitoring tool. It supports HTTP(S) checks, keyword checks, TCP port checks, TLS certificate expiry checks, and push (heartbeat) monitors, and it can send notifications to many channels.

Deployment: A dedicated VM

Ideally it runs on a **separate host** from the SOC stack, so a failure of the SOC host does not also silence the monitoring.

## 3. Monitoring Architecture

```mermaid
flowchart LR
    UK[Uptime Kuma]

    UK -->|HTTP / keyword| WD[Wazuh Dashboard]
    UK -->|HTTP / keyword| TH[TheHive]
    UK -->|HTTP / keyword| CX[Cortex]
    UK -->|HTTP / keyword| MI[MISP]
    UK -->|HTTP / keyword| SH[Shuffle]
    UK -->|certificate expiry| TLS[TLS certificates]

    AZ[Azure log collection] -.->|heartbeat push| UK

    UK -->|notification| CH[Email / chat channel]
    CH --> ON([On-call analyst])
```

## 4. What Is Monitored

| Monitor | Type | What it proves | Alert when |
|---|---|---|---|
| Wazuh Dashboard | HTTP(S) | The UI is reachable | No valid response |
| Wazuh Manager API | HTTP(S) | The manager and API are responding | No valid response |
| TheHive | HTTP(S) + keyword | Application is up and serving the expected page | Failure or keyword missing |
| Cortex | HTTP(S) + keyword | Enrichment engine is reachable | Failure or keyword missing |
| MISP | HTTP(S) + keyword | Threat intel platform is reachable | Failure or keyword missing |
| Shuffle | HTTP(S) | Automation platform is reachable | No valid response |
| Azure log collection | Push (heartbeat) | Ingestion is still running | Heartbeat not received on schedule |
| Host-level checks | Ping / TCP port | Hosts and key ports are alive | Unreachable |


### Why keyword checks
A plain "port is open" or "returns HTTP 200" check can pass even when the application is broken (for example a login page that loads but a backend that has failed). A keyword check confirms the response contains expected content, which catches many "up but broken" cases.

### Why a heartbeat for log collection
Log collection can stop without any service going down, and the SIEM simply stops receiving data. A normal uptime check will not notice. A **push monitor** reverses the logic: the collection job reports in on a schedule, and Uptime Kuma raises an alert when a report is missing.

## 5. Alerting

- Notification channel(s): Slack (webhook)
- Alerts should go to a channel the team actually watches, not an unmonitored mailbox
- Retries before alerting, to avoid noise from brief network blips
- Check in every specific time intervals

## 6. Response Runbook

What to do when each alert fires:

| Alert | First checks | Likely causes | Next step |
|---|---|---|---|
| Wazuh Dashboard / API down | Is the host reachable? Are the Wazuh services running? | Service crash, disk full, expired certificate | Restart the service, check logs and disk space |
| TheHive down | Container status, database health | Database not ready, out of memory, disk full | Check container logs, verify database containers, restart |
| Cortex down | Container status, Docker availability | Container crash, Docker daemon problem | Check logs and Docker status, restart |
| MISP down | Container status, database connection | Database container down, volume issue | Check logs and storage, restart |
| Shuffle down | Container/service status | Crash, resource exhaustion | Check logs, restart, then verify workflows still trigger |
| Azure heartbeat missed | Is the collection job running? | Expired credentials, API error, service stopped | Check module logs, credentials, and expiry dates; reprocess missing time window if needed |
| Certificate expiring | Which certificate and where it is used | Renewal not performed | Renew and redeploy the certificate |

General steps for any outage:
1. Confirm the alert is real (check the service directly)
2. Check host resources: disk, memory, CPU
3. Check container or service logs
4. Restart the component if appropriate
5. Verify the pipeline end to end after recovery
6. Record what happened, why, and how it was fixed. The recommended approach is to log each outage as a separate case in TheHive (tagged as an infrastructure issue) or in the team's ticketing system, so recurring problems become visible over time

## 7. End-to-End Pipeline Check (Recommended)

Uptime Kuma proves that components are reachable, not that the SOC is actually detecting and responding. A recommended addition is a **canary test**:

1. A scheduled job generates a harmless, recognizable test event
2. A dedicated Wazuh rule turns it into an alert
3. Shuffle forwards it and a test case appears in TheHive
4. A final step reports success to Uptime Kuma through a push monitor

If any link in the chain breaks, the heartbeat is missed and an alert fires. This catches failures that individual service checks cannot.


## 8. Backups and Recovery

**Current state:** automated backups were not implemented in this deployment. Recovery would have depended on rebuilding the containers and services from their configuration and on the persistent Docker volumes remaining intact. This is listed as a limitation and a priority improvement.

**Recommended backup plan** (not yet implemented):

| What | Why | Suggested frequency |
|---|---|---|
| TheHive database and attachments | Cases and evidence | Daily |
| MISP database and files | Threat intel and events | Daily |
| Cortex configuration and data | Analyzer settings and job history | Weekly, and after changes |
| Wazuh configuration (`ossec.conf`, custom rules, decoders, credentials files) | Detection logic and integration settings | After every change |
| Wazuh indexer data | Historical alerts | Snapshots on a schedule, based on retention needs |
| Shuffle workflows | Automation logic | Export after every change |
| Docker Compose files and `.env.example` | Rebuilding the stack | Keep in version control (never commit real secrets) |
| Uptime Kuma data | Monitor configuration | Weekly |

Principles:
- Store backups **off the host**, ideally in a separate location
- Encrypt backups that contain sensitive data
- **Test a restore** periodically, because an untested backup is not a reliable backup
- Keep secrets in a proper secrets store, not inside backups that many people can read

## 9. Limitations

- **No automated backups or tested restore procedure** (see section 8)
- Uptime Kuma shows availability, not detection quality
- Monitoring from a single location can miss network issues seen from elsewhere
- No monitoring for resource useage of each host/VM such as CPU, RAM
- No log-based alerts receiving
- No TLS certificate expiry tracker
 
## 10. Future Improvements

- Implement automated, off-host, encrypted backups and test restores regularly
- Add resource monitoring (CPU, memory, disk) with threshold alerts
- Monitor Docker container health and restarts
- TLS certificate expiry tracker
- Implement and monitor the end-to-end canary alert
- Add a status page for the SOC team
- Document and regularly test backup and restore
