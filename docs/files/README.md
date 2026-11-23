# Playbooks

Playbooks define how the SOC responds to a specific type of alert: what triggers it, what Shuffle automates, what the analyst checks, and when to escalate or close.

| Playbook | Trigger source | Main tools |
|---|---|---|
| [Brute force](brute-force.md) | Wazuh authentication-failure alerts | Wazuh, Shuffle, MISP, Cortex, TheHive |
| [Phishing](phishing.md) | User report or mail-related alert | Shuffle, Cortex, MISP, TheHive |
| [Suspicious Azure sign-in](suspicious-azure-signin.md) | Wazuh Azure / Entra ID alerts | Wazuh, Shuffle, MISP, Cortex, TheHive |

## Common Structure

Every playbook follows the same layout:

1. **Overview**: what the threat is and why it matters
2. **Trigger**: what starts the playbook
3. **Automated steps**: what Shuffle does without a human
4. **Analyst steps**: the manual investigation checklist
5. **Decision points**: how to classify and when to escalate
6. **Containment and response**
7. **Closure**: required notes and verdict
8. **MITRE ATT&CK mapping**

## Severity Guide

| Severity | Meaning | Example |
|---|---|---|
| Low | Likely noise or blocked attempt | Failed logins from a known scanner, no success |
| Medium | Suspicious, needs review | Many failures against several accounts |
| High | Probable compromise | Successful login after many failures, or from a malicious IP |
| Critical | Confirmed compromise or privileged account affected | Admin account takeover |

## Case Verdicts

Use consistent verdicts when closing cases in TheHive:
- **True positive**: real malicious activity
- **Benign true positive**: real event but authorized or expected
- **False positive**: detection fired incorrectly (feed this back into rule tuning)
- **Undetermined**: not enough data to decide (record what was missing)
