# ETDARS - Evidence Index

Agent 001: Ham0dy-linux (Ubuntu 26.04.1 LTS) - Wazuh agent v4.9.2
Agent 002: Windows-Endpoint (Windows 11 Pro 10.0.26300) - Wazuh agent v4.9.2
Manager: wazuh.manager, node01

Legend: **Pass** = the alert itself is captured in the screenshot. **Definition only** = the rule page is captured, the alert is not. **Not verified** = no runtime evidence yet.

## Windows endpoint

| # | File | What it shows | Test | Status |
|---|------|---------------|------|--------|
| 1 | ![win 01 encoded powershell calc](../screenshots/windows/win-01-encoded-powershell-calc.jpg) | `powershell.exe -EncodedCommand` launching calc.exe | TC-W1 Encoded PowerShell execution | Action performed, alert not in this shot |
| 2 | ![win 02 wazuh alerts powershell](../screenshots/windows/win-02-wazuh-alerts-powershell.jpg) | Rules 92057 (level 12) and 92213 (level 15) firing on the endpoint | TC-W1 | Pass |
| 3 | ![win 03 wazuh event list full](../screenshots/windows/win-03-wazuh-event-list-full.jpg) | Full event list: 92057, 92213, 60106 logon success, 92021 PowerShell delete | TC-W1 / TC-W3 | Pass |
| 4 | ![win 04 wazuh document details commandline](../screenshots/windows/win-04-wazuh-document-details-commandline.jpg) | Document details: commandLine, image, parent process, hashes | TC-W1 | Pass |
| 5 | ![win 05 wazuh mitre mapping 92057](../screenshots/windows/win-05-wazuh-mitre-mapping-92057.jpg) | Rule 92057 mapped to T1059.001, Execution / PowerShell | TC-W1 | Pass |
| 6 | ![win 06 wazuh agents dashboard](../screenshots/windows/win-06-wazuh-agents-dashboard.jpg) | Both agents registered and Active in the dashboard | Setup | Pass |
| 7 | ![win 07 wazuh logon failure 4625](../screenshots/windows/win-07-wazuh-logon-failure-4625.jpg) | Failed logon: status 0xc000006d, subStatus 0xc0000064, logonType 2 | TC-W2 Failed logon | Pass |
| 8 | ![win 08 wazuh rule 60122 mitre mapping](../screenshots/windows/win-08-wazuh-rule-60122-mitre-mapping.jpg) | Rule 60122, level 5, mapped to T1531 Impact / Account Access Removal, with GDPR/HIPAA/PCI/NIST mappings | TC-W2 | Pass |
| 9 | ![win 09 sysmon eventviewer events](../screenshots/windows/win-09-sysmon-eventviewer-events.jpg) | Sysmon Operational log on the endpoint: EID 1, 3, 5, 13, 22 | Setup - telemetry source | Pass |

## Ubuntu endpoint

| # | File | What it shows | Test | Status |
|---|------|---------------|------|--------|
| 1 | ![lin 01 kali ssh failed logins](../screenshots/ubuntu/lin-01-kali-ssh-failed-logins.jpg) | Repeated failed SSH logins from Kali, ending in Permission denied | TC-L1 SSH failed logins | Action performed |
| 2 | ![lin 02 wazuh linux dashboard auth failures](../screenshots/ubuntu/lin-02-wazuh-linux-dashboard-auth-failures.jpg) | Agent 001 dashboard: 15 authentication failures, 4 successes, groups authentication_failed / sshd / invalid_login | TC-L1 | Pass (note: 0 alerts at level 12+) |
| 3 | ![lin 03 wazuh rule 2502 definition](../screenshots/ubuntu/lin-03-wazuh-rule-2502-definition.jpg) | Rule 2502 definition, level 10, repeated login failures | TC-L1 | Definition only |
| 4 | ![lin 04 wazuh mitre attack dashboard](../screenshots/ubuntu/lin-04-wazuh-mitre-attack-dashboard.jpg) | MITRE ATT&CK view for agent 001: Brute Force and Password Guessing under Credential Access | TC-L1 | Pass |
| 5 | ![lin 05 wazuh rule 601 active response definition](../screenshots/ubuntu/lin-05-wazuh-rule-601-active-response-definition.jpg) | Rule 601 definition: Host Blocked by firewall-drop Active Response | TC-L2 Active Response | Definition only |

## Still missing

1. The runtime alert for rule 2502 on agent 001 (Events tab), so TC-L1 rests on an alert and not only on the dashboard.
2. Active Response proof for TC-L2: either a rule 601 alert in Events, or `iptables -L` output on the Ubuntu host showing the blocked source. Until one of these exists, describe Active Response as a planned capability, not a demonstrated result.
3. Install and architecture docs.

## Rules

- Mark a test Pass only when its own event evidence is in the screenshot.
- A rule definition page proves the rule exists, not that it fired.
- Mask IP addresses before publishing.

============ نهاية 1) test-cases/README.md ============

============ بداية 2) test-cases/windows/README.md ============
# Windows endpoint test cases

Endpoint: agent 002, `Windows-Endpoint`, Windows 11 Pro, Wazuh agent 4.9.2, Sysmon installed.

---

## TC-W1 - Encoded PowerShell execution

**Purpose:** confirm that a base64 encoded PowerShell command is detected as a process creation and mapped to ATT&CK.

**Steps**

1. Run on the endpoint:
```
powershell.exe -EncodedCommand YwBhAGwAYwAuAGUAeABlAA==
```
The encoded string decodes to `calc.exe`.
2. Open the Wazuh dashboard, filter to agent 002, and review the events.

**Expected:** a process creation alert for PowerShell with the encoded command line, mapped to T1059.001.

**Actual:** rules 92057 (level 12, PowerShell spawned a PowerShell process running a base64 encoded command) and 92213 (level 15, executable file dropped in a commonly used folder) both fired. The document detail shows the full command line, the image path, the parent process and the file hashes. The rule page maps 92057 to T1059.001, Execution / PowerShell.

**Evidence**

- ![win 01 encoded powershell calc](../../screenshots/windows/win-01-encoded-powershell-calc.jpg)
- ![win 02 wazuh alerts powershell](../../screenshots/windows/win-02-wazuh-alerts-powershell.jpg)
- ![win 03 wazuh event list full](../../screenshots/windows/win-03-wazuh-event-list-full.jpg)
- ![win 04 wazuh document details commandline](../../screenshots/windows/win-04-wazuh-document-details-commandline.jpg)
- ![win 05 wazuh mitre mapping 92057](../../screenshots/windows/win-05-wazuh-mitre-mapping-92057.jpg)

**Verdict:** Pass

---

## TC-W2 - Failed interactive logon

**Purpose:** confirm that a failed logon with an unknown user name is detected.

**Steps**

1. Attempt an interactive logon with a non-existent user name.
2. Review the alert in the dashboard.

**Expected:** a logon failure alert carrying the failure status and sub-status.

**Actual:** rule 60122 (level 5, Logon failure - unknown user or bad password). The event shows status `0xc000006d`, sub-status `0xc0000064` (user name does not exist) and logon type 2. The rule page maps it to T1531, Impact / Account Access Removal, and carries GDPR, HIPAA, PCI DSS and NIST 800-53 compliance references.

**Evidence**

- ![win 07 wazuh logon failure 4625](../../screenshots/windows/win-07-wazuh-logon-failure-4625.jpg)
- ![win 08 wazuh rule 60122 mitre mapping](../../screenshots/windows/win-08-wazuh-rule-60122-mitre-mapping.jpg)

**Verdict:** Pass

---

## TC-W3 - PowerShell file deletion

**Purpose:** confirm that file deletion performed through PowerShell is recorded.

**Actual:** rule 92021 (PowerShell was used to delete files or directories) appears in the same event window.

**Evidence:** ![win 03 wazuh event list full](../../screenshots/windows/win-03-wazuh-event-list-full.jpg)

**Verdict:** Pass

---

## TC-W0 - Telemetry source

**Purpose:** confirm Sysmon is installed and producing events on the endpoint.

**Actual:** Event Viewer, `Microsoft-Windows-Sysmon/Operational` shows event IDs 1, 3, 5, 13 and 22 being written.

**Evidence:** ![win 09 sysmon eventviewer events](../../screenshots/windows/win-09-sysmon-eventviewer-events.jpg)

**Verdict:** Pass
