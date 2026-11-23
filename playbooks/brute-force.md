# Playbook: Brute Force / Password Guessing

## 1. Overview
Attackers repeatedly try passwords against a service (SSH, RDP, web login, VPN) to gain access. It is common, so the goal is to separate harmless internet noise from attacks that succeed or target valuable accounts.

## 2. Trigger
- Wazuh alert indicating multiple authentication failures from one source or against one account
- A successful login following a burst of failures (higher severity)

## 3. Workflow

```mermaid
flowchart TD
    A[Wazuh brute-force alert] --> B[Shuffle: extract source IP, username, host]
    B --> C[Check IP in MISP]
    B --> D[Cortex: IP reputation analyzers]
    C --> E{Known malicious?}
    D --> E
    E -->|Yes| F[Raise severity]
    E -->|No| G[Keep severity]
    F --> H[Create TheHive case]
    G --> H
    H --> I{Successful login after failures?}
    I -->|Yes| J[High priority: treat as possible compromise]
    I -->|No| K[Analyst review / low-priority handling]
    J --> L[Containment]
    K --> M[Close or tune]
```

## 4. Automated Steps (Shuffle)
1. Receive the alert and extract: source IP, target account, target host, number of failures, time window
2. Look up the IP in MISP
3. Run IP reputation analyzers through Cortex
4. Create a TheHive case with observables and enrichment results attached
5. Increase severity if the IP is known malicious or if any success follows the failures
6. Notify the team channel for medium severity and above

## 5. Analyst Steps
- [ ] Review the number, rate, and time span of failures
- [ ] Is the source internal or external? Is it a known scanner, VPN, or partner?
- [ ] Is a single account targeted, or many (password spraying)?
- [ ] Did any attempt **succeed**? Check logs for a success from the same source
- [ ] If successful: what did the account do afterward (new processes, new accounts, data access, lateral movement)?
- [ ] Is the targeted service exposed to the internet when it should not be?
- [ ] Is the account privileged or a service account?

## 6. Decision Points

| Finding | Action |
|---|---|
| Failures only, external, no success | Low or medium; consider blocking the source; close as blocked attempt |
| Failures against many accounts (spraying) | Medium; check all targeted accounts for a success; review exposure |
| Success after failures | High; start containment immediately |
| Privileged account involved | Critical; escalate |

## 7. Containment and Response
- Block the source IP at the firewall (with approval if automated)
- Reset the password and revoke active sessions for any compromised account
- Enforce MFA where it is missing
- Review the account's activity after the successful login
- Reduce exposure (restrict the service to VPN, rate limiting, account lockout policy)

## 8. Closure
Record in TheHive: source IPs, accounts affected, whether any attempt succeeded, actions taken, and a verdict. Note any rule tuning needed (for example, thresholds that produce false positives).

## 9. MITRE ATT&CK
- T1110 Brute Force (including T1110.001 Password Guessing and T1110.003 Password Spraying)
- T1078 Valid Accounts (if a login succeeds)
