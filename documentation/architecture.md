
# Wazuh Lab Architecture

## Overview

The lab uses a centralized security monitoring architecture with a Wazuh Manager hosted on Ubuntu and a Kali Linux endpoint enrolled as a Wazuh agent.

The manager receives and analyzes security information from the monitored endpoint. The Wazuh dashboard provides an interface for reviewing agent status, file integrity events, security configuration assessment results, and authentication-related security events.

## Lab Components

| Component | Role |
|---|---|
| Ubuntu Server | Hosts the Wazuh Manager environment |
| Wazuh Manager | Centralized security event analysis and management |
| Wazuh Dashboard | Security monitoring and event visualization |
| Kali Linux | Monitored endpoint |
| Wazuh Agent | Collects and forwards endpoint information |
| FIM | Monitors configured files and directories |
| SCA | Evaluates system security configuration |
| SSH | Protocol used for authentication testing |

## Network Information

| System | IP Address |
|---|---|
| Ubuntu Wazuh Manager | 192.168.42.134 |
| Kali Linux Agent | 192.168.42.131 |

These addresses represent the lab configuration shown in the captured evidence.

## Data Flow

1. The Kali Linux endpoint runs the Wazuh agent.
2. The agent communicates with the Wazuh Manager.
3. Endpoint information and security events are forwarded to the manager.
4. Wazuh processes the collected information.
5. The dashboard displays agent status and security monitoring results.
6. FIM and SCA provide additional endpoint visibility.

## Architecture Diagram

```text
+-----------------------------+
|       Ubuntu Server         |
|                             |
|       Wazuh Manager         |
|       Wazuh Dashboard       |
+--------------+--------------+
               |
               | Agent communication
               |
+--------------v--------------+
|        Kali Linux           |
|                             |
|        Wazuh Agent          |
|                             |
|   File Integrity Monitoring |
|   SSH Authentication Events |
|   Endpoint Security Data    |
+-----------------------------+
```

## Monitoring Capabilities Demonstrated

- Agent registration and connectivity.
- File integrity event detection.
- Security Configuration Assessment.
- SSH authentication failure monitoring.

## Scope

This documentation describes the architecture demonstrated in the available lab evidence. Exact deployment commands, container configuration, and network settings should be verified against the original installation before attempting a fresh reproduction.
