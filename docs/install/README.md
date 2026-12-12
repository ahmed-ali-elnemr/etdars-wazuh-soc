# Installation

Written for a Linux manager host and two endpoints. Replace `<manager-ip>` with the manager address on the private network.

## 1. Manager

The manager is deployed with Docker. The stack brings up the manager, the indexer and the dashboard.

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.9.2
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Check that the containers are healthy:

```bash
docker compose ps
```

The dashboard is then reachable on port 443 of the manager host. Change the default admin password before exposing anything.

## 2. Ubuntu endpoint (agent 001)

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee /etc/apt/sources.list.d/wazuh.list
apt update
WAZUH_MANAGER="<manager-ip>" apt install wazuh-agent
systemctl daemon-reload
systemctl enable --now wazuh-agent
```

## 3. Windows endpoint (agent 002)

1. Install Sysmon with a configuration that logs process creation, network connections and registry changes.
2. Install the Wazuh agent for Windows and set the manager address during setup.
3. Start the service and confirm the agent shows as Active in the dashboard.

```powershell
msiexec.exe /i wazuh-agent-4.9.2.msi /q WAZUH_MANAGER="<manager-ip>"
Start-Service WazuhSvc
```

## 4. Verify

Both agents should appear under Endpoints with status **Active**:

- 001 `Ham0dy-linux` - Ubuntu 26.04.1 LTS
- 002 `Windows-Endpoint` - Windows 11 Pro

Evidence: ![win 06 wazuh agents dashboard](../../screenshots/windows/win-06-wazuh-agents-dashboard.jpg)

## Notes

- Do not commit agent keys, passwords or real IP addresses to this repository.
- Keep the manager off the public internet.
