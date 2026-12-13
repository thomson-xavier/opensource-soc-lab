# Playbook: Suspicious Azure / Entra ID Sign-in

## 1. Overview
Cloud identities are a primary target. A stolen credential or token lets an attacker access email, files, and applications without touching any endpoint. This playbook covers sign-ins that look unusual or risky, using logs ingested through the Azure module in Wazuh.

## 2. Trigger
Wazuh alerts based on Azure / Entra ID logs, such as:
- Many failed sign-ins followed by a success
- Sign-in from an unusual country or impossible travel
- Sign-in using legacy authentication
- Sign-in without MFA where MFA is expected
- Sign-in from a known malicious IP

## 3. Workflow

```mermaid
flowchart TD
    A[Wazuh Azure sign-in alert] --> B[Shuffle: extract user, IP, location, app, result]
    B --> C[MISP: IP check]
    B --> D[Cortex: IP reputation / geolocation]
    C --> E[Create TheHive case]
    D --> E
    E --> F{Analyst: legitimate sign-in?}
    F -->|Confirmed by user| G[Close as benign]
    F -->|Not legitimate / unsure| H[Containment]
    H --> I[Investigate post-sign-in activity]
    I --> J[Recovery and closure]
```

## 4. Automated Steps (Shuffle)
1. Receive the alert and extract: user principal name, source IP, location, application, authentication result, MFA status, timestamp
2. Check the IP in MISP
3. Run IP reputation and geolocation analyzers through Cortex
4. Create a TheHive case with the enrichment attached
5. Raise severity if the IP is malicious, the account is privileged, or there was a success after many failures
6. Notify the team channel; optionally prepare (but do not auto-run) a user-contact message

## 5. Analyst Steps
- [ ] Review the user's recent sign-in history: usual locations, devices, and times
- [ ] Is the location or IP plausible (VPN, travel, mobile network)?
- [ ] Was MFA satisfied? Was legacy authentication used?
- [ ] Did the sign-in succeed or fail?
- [ ] **Contact the user** through a trusted channel to confirm the activity
- [ ] If not legitimate, review **after-sign-in activity**:
  - New mailbox rules or forwarding
  - New MFA methods or changed authentication settings
  - New application consents or service principals
  - Role or group changes
  - Service principal sign-ins and Microsoft Graph activity (mass mailbox or directory access) for the account's apps and tokens, if those logs are collected
  - File or mailbox access patterns
- [ ] Check whether other users were targeted from the same IP

## 6. Decision Points

| Finding | Action |
|---|---|
| User confirms the sign-in | Close as benign true positive; note the reason |
| Failed attempts only | Medium or low; consider blocking the IP; monitor the account |
| Successful sign-in, user denies it | High; start containment immediately |
| Privileged account affected | Critical; escalate and expand the review |
| Signs of persistence (mailbox rules, new consents, new MFA method) | High; full account remediation |

## 7. Containment and Response
- Reset the password and revoke all active sessions and tokens (with approval)
- Re-register or review MFA methods
- Remove malicious mailbox rules, forwarding, and unauthorized app consents
- Block the malicious IP or apply conditional access restrictions
- Review other accounts that signed in from the same source
- If a privileged role was assigned, remove it and review related changes

## 8. Closure
Record: affected account, source IPs, time window, whether sign-in succeeded, what the attacker did, actions taken, and verdict. Add confirmed indicators to MISP and note any detection tuning (for example, VPN ranges that cause false positives).

## 9. MITRE ATT&CK
- T1078 Valid Accounts (T1078.004 Cloud Accounts)
- T1110 Brute Force
- T1556 Modify Authentication Process (if MFA is changed)
- T1098 Account Manipulation (roles, consents)
- T1114 Email Collection (if mailbox access or forwarding is found)
