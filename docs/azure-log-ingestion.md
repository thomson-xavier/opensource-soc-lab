# Azure Log Ingestion

This document describes how Azure and Entra ID logs are brought into the SOC using the **Wazuh module for Azure** (the `azure-logs` wodle), so cloud events go through the same detection and response pipeline as endpoint events.

Reference: [Wazuh documentation: Monitoring Azure platform and services](https://documentation.wazuh.com/current/cloud-security/azure/platform-and-services.html)

## 1. Purpose

Identity and cloud activity are common attack targets (credential theft, token abuse, privilege escalation), and endpoint logs alone do not show them. Ingesting Azure logs gives the SOC visibility into:

- Who signed in, from where, and whether it succeeded
- Changes to users, roles, groups, and applications
- Operations performed on Azure resources

## 2. Collection Methods

The Wazuh Azure module can collect from three kinds of source. Each is configured as its own block inside one `azure-logs` module section.

| Method | What it reads | Typical use |
|---|---|---|
| **Azure Log Analytics** | Queries a Log Analytics workspace through its REST API (for example the `AzureActivity` table) | Activity and platform logs already sent to a workspace |
| **Microsoft Graph** | Calls Graph endpoints such as `auditLogs/directoryAudits` | Entra ID audit and sign-in style identity events |
| **Azure Storage** | Reads log blobs from a storage account container | Logs exported from Azure Monitor diagnostic settings |

### 2.1 Additional Entra ID Log Sources (recommended extension)

Sign-in and audit logs alone leave gaps. Applications and tokens can be abused without any interactive user sign-in, and those events appear in other Entra ID log categories. Microsoft Entra diagnostic settings can route the following categories to a Log Analytics workspace, a storage account, or an Event Hub:

| Log category | What it shows | Why it matters |
|---|---|---|
| `ServicePrincipalSignInLogs` | Sign-ins by applications and service principals using secrets or certificates | Malicious or compromised app credentials |
| `ManagedIdentitySignInLogs` | Sign-ins by managed identities | Unusual use of Azure-managed identities |
| `NonInteractiveUserSignInLogs` | Sign-ins on behalf of a user by a client app, using a token | Token reuse and background access |
| `MicrosoftGraphActivityLogs` | HTTP requests made to the Microsoft Graph API in the tenant | Token theft and malicious app activity, such as mass mailbox or directory access |

With the Wazuh Azure module, these can be collected through the **Log Analytics** or **Storage** method once the diagnostic setting routes them there. They are not covered by the Graph request used for directory audit logs, so check the module documentation for which sources each method supports.

Points to plan for:
- **Volume and cost:** Graph activity logs can be very large, so estimate ingestion and storage before enabling them, and set a retention policy on the Wazuh indexer from the start.
- **Licensing and availability:** Microsoft documents some of these categories as preview or as requiring specific Entra ID licensing, so check the current Microsoft documentation.
- **Parsing:** custom decoders and rules are needed to extract the app ID, service principal, source IP, and requested API path.
- **Correlation:** route Graph activity logs together with sign-in logs where possible, so a token request can be matched to the later API activity.

**Status:** documented as a recommended extension to the base design, not as part of the original deployment.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Azure
        EID[Entra ID]
        LA[Log Analytics workspace]
        ST[Storage account]
    end

    EID -->|Graph API| W
    LA -->|REST API| W
    ST -->|blob read| W

    W[Wazuh manager<br/>azure-logs module] --> R[Decoders and rules]
    R --> I[(Wazuh Indexer)]
    R -->|alerts| S[Shuffle]
    S --> T[TheHive]
    W -.->|monitored by| U[Uptime Kuma]
```

The module can run on the **Wazuh manager** or on a **Wazuh agent**. The manager already includes the required Python dependencies, while an agent needs them installed manually. I used Wazuh manager for this build.

## 4. Prerequisites

- **Python 3** (the module documentation lists support for versions 3.8 to 3.13) with `pip`
- On a manager: dependencies are included
- On an agent: install the Azure storage and supporting Python libraries, preferably inside a virtual environment. If a virtual environment is used, the interpreter path in the module's script must be updated to match.
- An **Entra ID app registration** (for Log Analytics and Graph) or a **storage account** (for Storage)

## 5. Authentication

Credentials are placed in a small plain-text file of `field = value` lines, and the module configuration points to it with the `auth_path` setting.

| Source | Fields in the credentials file |
|---|---|
| Log Analytics and Graph | `application_id`, `application_key` (from an Entra ID app registration and its client secret) |
| Storage | `account_name`, `account_key` (from the storage account's access keys) |

Good practice:
- Restrict the credentials file so only the Wazuh service account can read it
- Never commit credentials, tenant IDs, or workspace IDs to the repository
- Give the app registration the minimum read permissions needed for the logs collected
- Choose a secret lifetime deliberately, and track the expiry date so the secret is rotated before it lapses

## 6. Example Configuration (sanitized)

The structure below follows the Wazuh documentation example. All values are placeholders.

```xml
<wodle name="azure-logs">
  <disabled>no</disabled>
  <run_on_start>yes</run_on_start>

  <log_analytics>
    <auth_path>/var/ossec/wodles/credentials/log_analytics_credentials</auth_path>
    <tenantdomain>example.onmicrosoft.com</tenantdomain>
    <request>
      <query>AzureActivity</query>
      <workspace>00000000-0000-0000-0000-000000000000</workspace>
      <time_offset>1d</time_offset>
    </request>
  </log_analytics>

  <graph>
    <auth_path>/var/ossec/wodles/credentials/graph_credentials</auth_path>
    <tenantdomain>example.onmicrosoft.com</tenantdomain>
    <request>
      <query>auditLogs/directoryAudits</query>
      <time_offset>1d</time_offset>
    </request>
  </graph>

  <storage>
    <auth_path>/var/ossec/wodles/credentials/storage_credentials</auth_path>
    <container name="insights-activity-logs">
      <blobs>.json</blobs>
      <content_type>json_inline</content_type>
      <time_offset>24h</time_offset>
    </container>
  </storage>
</wodle>
```

## 7. Reprocessing Older Logs

The module can be run manually with a `--reparse` option to fetch and process older logs from a chosen starting point. Use it with care: it can generate **duplicate alerts**. It is useful when onboarding a new source or recovering from a gap in collection.

## 8. Detection Use Cases

| Detection | Why it matters | MITRE ATT&CK |
|---|---|---|
| Multiple failed sign-ins followed by a success | Possible password guessing or spraying | T1110 Brute Force |
| Sign-in from an unusual country or impossible travel | Possible account compromise | T1078 Valid Accounts |
| Privileged role assigned to a user | Possible privilege escalation | T1098 Account Manipulation |
| New application consent or service principal | Possible persistence or OAuth abuse | T1098 |
| MFA disabled or modified for a user (planned) | Weakened account protection | T1556 Modify Authentication Process |
| Service principal sign-in from a new IP or location (recommended) | Possible stolen app credential | T1078.004 Cloud Accounts |
| New credential added to an app, followed by a sign-in with it (recommended) | Possible persistence through app credentials | T1098.001 Additional Cloud Credentials |
| High-volume Graph API calls enumerating users, groups, or mailboxes from one app or token (recommended) | Possible reconnaissance or data collection | T1087.004 Cloud Account Discovery, T1114 Email Collection |
| Graph activity from an IP different from the one that signed in for the same token (recommended) | Possible token theft | T1528 Steal Application Access Token |


## 9. Alert Handling

1. Collected events are decoded and matched against Wazuh rules.
2. Matching events produce alerts, which are forwarded to Shuffle.
3. Shuffle extracts the user and source IP, checks them in MISP, and creates a case in TheHive.
4. Cortex analyzers enrich the observables, and an analyst triages the case.

See the Azure sign-in playbook in `playbooks/`.

## 10. Reliability and Failure Handling

The main risk with log collection is **silent failure**: if collection stops, nothing errors in the SIEM, data is simply missing.

| Failure | Mitigation |
|---|---|
| Collection stops or the module is disabled | Monitor it with Uptime Kuma (heartbeat or log-based check) |
| App secret or storage key expires or is rotated | Track expiry dates and rotate before they lapse |
| Gaps in collected data | Use `time_offset` windows that overlap, and `--reparse` carefully to backfill |
| Duplicate events after reprocessing | Expect duplicates when using `--reparse` and account for them during triage |
| Schema or format changes by Microsoft | Review decoders and rules after changes |

## 11. Security Considerations

- Logs contain personal data such as usernames and IP addresses, so access to the SIEM should be role-based.
- Retention should follow the organization's policy.
- The host running the module should be hardened and have restricted outbound access.

## 12. Challenges and Lessons

- There is no inbuilt connector for Azure, so I need to do a littile research and found it in official wazuh documentation
- Since I was new to Azure environment, It took some time to figure our things
- Setting up detection rules was also little tricky since it's my first time

## 13. Future Improvements

- Implement the additional Entra ID sources in section 2.1 (service principal sign-ins, managed identity sign-ins, Graph activity logs)
- Add more sources (Defender alerts, Key Vault)
- Add user and IP enrichment such as geolocation
- Add approval-based automated responses (disable user, revoke sessions)
- Add automated tests for custom decoders and rules
