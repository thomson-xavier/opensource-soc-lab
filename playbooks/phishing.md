# Playbook: Phishing

## 1. Overview
Phishing emails try to steal credentials, deliver malware, or trick users into actions such as payments. Fast triage matters because one click can lead to account compromise.

## 2. Trigger
- A user reports a suspicious email (for example, to a dedicated mailbox)
- A mail-security or Wazuh alert flags a suspicious message, link, or attachment

## 3. Workflow

```mermaid
flowchart TD
    A[Reported suspicious email] --> B[Shuffle: parse headers, URLs, attachments, sender]
    B --> C[Cortex: URL, domain, and file-hash analyzers]
    B --> D[MISP: check indicators]
    C --> E{Malicious?}
    D --> E
    E -->|Yes| F[Create high-severity TheHive case]
    E -->|Unclear| G[Create case for analyst review]
    E -->|No| H[Reply to user, close as benign]
    F --> I[Scope: who received / clicked / opened?]
    G --> I
    I --> J[Containment]
    J --> K[User communication and closure]
```

## 4. Automated Steps (Shuffle)
1. Receive the reported email and extract observables: sender address, reply-to, originating IP, subject, URLs, attachment hashes, and domains
2. Check each observable against MISP
3. Run Cortex analyzers: URL and domain reputation, file-hash reputation, and sandbox analysis for attachments where available
4. Create a TheHive case with all observables and analyzer reports
5. Send the reporting user an automatic acknowledgement
6. Escalate severity if any indicator is flagged malicious

## 5. Analyst Steps
- [ ] Check authentication results in headers (SPF, DKIM, DMARC) and compare sender, reply-to, and return-path
- [ ] Look for lookalike domains and urgency or payment-request language
- [ ] Inspect links safely (analyzer results or sandbox, never by clicking)
- [ ] Review attachment analysis results
- [ ] **Scope:** who else received the message? Search mail logs for the same sender, subject, or URL
- [ ] **Impact:** did anyone click the link, open the attachment, or enter credentials? Check proxy, DNS, endpoint, and sign-in logs
- [ ] If credentials may have been entered, check that account's sign-ins for suspicious activity

## 6. Decision Points

| Finding | Action |
|---|---|
| Legitimate email (false alarm) | Inform the user, close as false positive |
| Malicious, nobody interacted | Remove the messages, block indicators, close |
| Malicious, a user clicked | Treat as possible compromise; reset credentials and check the account and endpoint |
| Malware attachment opened | Isolate the endpoint and start the malware response |
| Business email compromise or payment fraud | Escalate to management and finance immediately |

## 7. Containment and Response
- Remove or quarantine the message from all mailboxes
- Block the sender, domain, and URLs at the mail gateway, proxy, or DNS
- Reset passwords and revoke sessions for affected users
- Add confirmed indicators to MISP for future detection
- Isolate affected endpoints if malware executed

## 8. Closure
Record: indicators, number of recipients, who interacted, actions taken, and verdict. Provide feedback to the reporting user. Consider whether awareness training or a mail-filter rule change is needed.

## 9. MITRE ATT&CK
- T1566 Phishing (T1566.001 Attachment, T1566.002 Link)
- T1204 User Execution
- T1078 Valid Accounts (if credentials were stolen)
