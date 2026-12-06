# ETDARS - Evidence Index

Agent 001: Ham0dy-linux (Ubuntu 26.04.1 LTS) - Wazuh agent v4.9.2
Agent 002: Windows-Endpoint (Windows 11 Pro 10.0.26300) - Wazuh agent v4.9.2
Manager: wazuh.manager, node01

Legend: **Pass** = the alert itself is captured in the screenshot. **Definition only** = the rule page is captured, the alert is not. **Not verified** = no runtime evidence yet.

## Windows endpoint

| # | File | What it shows | Test | Status |
|---|------|---------------|------|--------|
| 1 | screenshots/windows/win-01-encoded-powershell-calc.png | `powershell.exe -EncodedCommand` launching calc.exe | TC-W1 Encoded PowerShell execution | Action performed, alert not in this shot |
| 2 | screenshots/windows/win-02-wazuh-alerts-powershell.png | Rules 92057 (level 12) and 92213 (level 15) firing on the endpoint | TC-W1 | Pass |
| 3 | screenshots/windows/win-03-wazuh-event-list-full.png | Full event list: 92057, 92213, 60106 logon success, 92021 PowerShell delete | TC-W1 / TC-W3 | Pass |
| 4 | screenshots/windows/win-04-wazuh-document-details-commandline.png | Document details: commandLine, image, parent process, hashes | TC-W1 | Pass |
| 5 | screenshots/windows/win-05-wazuh-mitre-mapping-92057.png | Rule 92057 mapped to T1059.001, Execution / PowerShell | TC-W1 | Pass |
| 6 | screenshots/windows/win-06-wazuh-agents-both-active.png | Both agents registered and Active in the dashboard | Setup | Pass |
| 7 | screenshots/windows/win-07-wazuh-logon-failure-4625.png | Failed logon: status 0xc000006d, subStatus 0xc0000064, logonType 2 | TC-W2 Failed logon | Pass |
| 8 | screenshots/windows/win-08-wazuh-rule-60122-mitre-mapping.png | Rule 60122, level 5, mapped to T1531 Impact / Account Access Removal, with GDPR/HIPAA/PCI/NIST mappings | TC-W2 | Pass |
| 9 | screenshots/windows/win-09-sysmon-eventviewer-events.png | Sysmon Operational log on the endpoint: EID 1, 3, 5, 13, 22 | Setup - telemetry source | Pass |

## Ubuntu endpoint

| # | File | What it shows | Test | Status |
|---|------|---------------|------|--------|
| 1 | screenshots/ubuntu/lin-01-kali-ssh-failed-logins.png | Repeated failed SSH logins from Kali, ending in Permission denied | TC-L1 SSH failed logins | Action performed |
| 2 | screenshots/ubuntu/lin-02-wazuh-linux-dashboard-auth-failures.png | Agent 001 dashboard: 15 authentication failures, 4 successes, groups authentication_failed / sshd / invalid_login | TC-L1 | Pass (note: 0 alerts at level 12+) |
| 3 | screenshots/ubuntu/lin-03-wazuh-rule-2502-definition.png | Rule 2502 definition, level 10, repeated login failures | TC-L1 | Definition only |
| 4 | screenshots/ubuntu/lin-04-wazuh-mitre-attack-dashboard.png | MITRE ATT&CK view for agent 001: Brute Force and Password Guessing under Credential Access | TC-L1 | Pass |
| 5 | screenshots/ubuntu/lin-05-wazuh-rule-601-active-response-definition.png | Rule 601 definition: Host Blocked by firewall-drop Active Response | TC-L2 Active Response | Definition only |

## Still missing

1. The runtime alert for rule 2502 on agent 001 (Events tab), so TC-L1 rests on an alert and not only on the dashboard.
2. Active Response proof for TC-L2: either a rule 601 alert in Events, or `iptables -L` output on the Ubuntu host showing the blocked source. Until one of these exists, describe Active Response as a planned capability, not a demonstrated result.
3. Install and architecture docs.

## Rules

- Mark a test Pass only when its own event evidence is in the screenshot.
- A rule definition page proves the rule exists, not that it fired.
- Mask IP addresses before publishing.
