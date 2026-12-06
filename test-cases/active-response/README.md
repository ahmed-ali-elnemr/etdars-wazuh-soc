# Active Response

## What it is

Active Response lets the manager run a script on an agent when a rule with an Active Response command matches. In this lab the intended behaviour is `firewall-drop`: when a source host produces a brute-force pattern, the agent adds a firewall rule that drops traffic from that host for a configured period.

## Rule

| ID | Description | Level | Script | Type |
|----|-------------|-------|--------|------|
| 601 | Host blocked by firewall-drop Active Response | 3 | firewall-drop | add |
| 602 | Host unblocked by firewall-drop Active Response | 3 | firewall-drop | delete |

## Configuration

In `ossec.conf` on the manager:

```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>2502</rules_id>
  <timeout>600</timeout>
</active-response>
```

## Verification

A block is proven by one of:

1. A rule 601 alert in the Events view, or
2. `iptables -L -n` on the affected host showing the source address in the drop chain.

## Status

Planned. The rule exists in the default ruleset and is documented here, but the block has not yet been demonstrated with runtime evidence. It is described in the presentation as a capability of the lab, not as a completed result.
