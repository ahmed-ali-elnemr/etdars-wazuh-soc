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
