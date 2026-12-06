
# Wazuh Agent Configuration and Enrollment

## Overview

A Kali Linux endpoint was enrolled with the Wazuh Manager to enable centralized endpoint monitoring.

The agent provided endpoint security information to the manager for analysis and visualization through the Wazuh dashboard.

## Agent Details

| Field | Value |
|---|---|
| Agent ID | 004 |
| Agent Name | kali |
| Agent IP | 192.168.42.131 |
| Operating System | Kali GNU/Linux 2024.3 |
| Agent Version | 4.7.5 |
| Group | default |
| Status | Active |

## Manager Details

The Wazuh Manager was running locally on the Ubuntu server.

The agent control output showed:

- Manager ID: 000
- Manager status: Active/Local
- Kali agent ID: 004
- Kali agent status: Active

## Agent Connectivity Validation

The agent list was checked using the Wazuh agent control utility:

```bash
sudo /var/ossec/bin/agent_control -l
```

The output confirmed that the Kali endpoint was registered and active.

## Dashboard Validation

The Wazuh Agents dashboard showed:

- One active agent.
- Zero disconnected agents.
- Zero pending agents.
- Zero agents that had never connected.
- 100% agent coverage.

## Result

The Kali endpoint was successfully enrolled and its active connectivity was confirmed through both the command-line agent listing and the Wazuh dashboard.

- `screenshots/01-wazuh-agent-registration.webp`
- `screenshots/02-wazuh-agent-dashboard.webp`
