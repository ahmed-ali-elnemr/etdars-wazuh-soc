# ETDARS - Wazuh SOC/SIEM Lab

Graduation project by a 5-person team: a small SOC lab built on Wazuh.

## Overview
A lab that collects security logs from endpoints, detects suspicious activity with rules mapped to MITRE ATT&CK, and responds using Wazuh Active Response.

## Architecture
- Wazuh server running in Docker
- Windows endpoint with Sysmon
- Ubuntu endpoint
- Private connectivity between machines using Tailscale

## My part: Testing and Documentation
- Test cases and expected results
- Install and run documentation
- Recording results with screenshots
- Presentation and live demo

## Repository structure
- docs/ : install and run guides
- test-cases/ : test case files
- screenshots/ : evidence (reviewed, no sensitive data)

## Status
Testing and documentation phase. Windows detection tests complete; Active Response pending runtime evidence.

## Team
Five members. Testing and documentation: Ahmed Elnemr.

## Notes
No real IPs, passwords or keys are stored in this repository.
