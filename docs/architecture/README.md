# Architecture

## Overview

```
                    private mesh network
  +--------------+        +-----------------+        +------------------+
  |  Windows 11  |        |  wazuh.manager  |        | Ubuntu 26.04 LTS |
  |  Endpoint    |        |  node01         |        |  Endpoint        |
  |  agent 002   | -----> |  manager        | <----- |  agent 001       |
  |  Sysmon      |        |  indexer        |        |  auditd / auth   |
  +--------------+        |  dashboard      |        +------------------+
                          +-----------------+
```

## Components

**Wazuh manager (node01).** Runs as a Docker deployment on the lab host. Receives events from both agents, applies decoders and rules, raises alerts, and feeds the indexer that backs the dashboard.

**Windows endpoint (agent 002).** Windows 11 Pro with the Wazuh agent and Sysmon installed. Sysmon writes process creation (EID 1), network connection (EID 3), process termination (EID 5), registry value set (EID 13) and DNS query (EID 22) events to its own operational log. The agent forwards that channel to the manager.

**Ubuntu endpoint (agent 001).** Ubuntu 26.04.1 LTS with the Wazuh agent. Ships syslog, SSH authentication events, PAM and auditd records.

**Network.** All hosts sit on a private mesh network. There is no public exposure of the manager or the dashboard; testing is done from inside the lab.

## Data flow

1. A host produces a local event (Sysmon event, SSH failure, registry change).
2. The Wazuh agent reads the local log and forwards it to the manager over the encrypted agent channel.
3. The manager decodes the event, matches rules, and assigns a level, groups and MITRE technique.
4. Alerts land in the indexer and appear in Threat Hunting, the agent dashboard and the MITRE ATT&CK view.
5. For rules configured with Active Response, the manager can instruct the agent to run a response script.

## Detection mapping

| Rule | Description | Level | ATT&CK |
|------|-------------|-------|--------|
| 92057 | PowerShell spawned a PowerShell process running a base64 encoded command | 12 | T1059.001 - Execution / PowerShell |
| 92213 | Executable file dropped in folder commonly used by malware | 15 | - |
| 60122 | Logon failure - unknown user or bad password | 5 | T1531 - Impact / Account Access Removal |
| 2502 | User missed the password more than one time | 10 | - |
| 601 | Host blocked by firewall-drop Active Response | 3 | - |

Rule pages are definitions. The alerts themselves are what the evidence folder documents.
