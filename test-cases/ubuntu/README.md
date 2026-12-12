# Ubuntu endpoint test cases

Endpoint: agent 001, `Ham0dy-linux`, Ubuntu 26.04.1 LTS, Wazuh agent 4.9.2.

---

## TC-L1 - Repeated SSH failed logins

**Purpose:** confirm that repeated failed SSH authentication is detected on the Linux endpoint.

**Steps**

1. From a Kali host, attempt SSH authentication against the Ubuntu endpoint with wrong credentials several times.
2. Review the alerts on agent 001.

**Expected:** authentication failure alerts, and a rule for repeated failures.

**Actual:** the Kali session ends in `Permission denied (publickey,password)`. The agent dashboard for 001 shows 15 authentication failures and 4 successes, with the groups `authentication_failed`, `sshd` and `invalid_login` present. Rule 2502 (level 10, user missed the password more than one time) is the rule that covers repeated failures; the rule definition page is captured. The MITRE ATT&CK view for the agent shows Brute Force and Password Guessing under Credential Access.

**Evidence**

- ![lin 01 kali ssh failed logins](../../screenshots/ubuntu/lin-01-kali-ssh-failed-logins.jpg)
- ![lin 02 wazuh linux dashboard auth failures](../../screenshots/ubuntu/lin-02-wazuh-linux-dashboard-auth-failures.jpg)
- ![lin 03 wazuh rule 2502 definition](../../screenshots/ubuntu/lin-03-wazuh-rule-2502-definition.jpg)
- ![lin 04 wazuh mitre attack dashboard](../../screenshots/ubuntu/lin-04-wazuh-mitre-attack-dashboard.jpg)

**Note:** the captured rule 2502 page is a definition, not an alert. The alert list for 2502 is still to be captured.

**Verdict:** Detected at dashboard level; rule-level alert capture pending

---

## TC-L2 - Active Response

**Purpose:** confirm that the manager can instruct the agent to block a source host after a brute-force pattern.

**Status:** Planned. Rule 601 (Host blocked by firewall-drop Active Response, level 3) is present and documented, but no block has been demonstrated yet.

**To complete:** either capture a rule 601 alert in the Events view, or run `iptables -L -n` on the Ubuntu host after a failed-login burst and capture the blocked source.

**Evidence:** ![lin 05 wazuh rule 601 active response definition](../../screenshots/ubuntu/lin-05-wazuh-rule-601-active-response-definition.jpg) (definition only)
