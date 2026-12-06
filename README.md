
# Wazuh SIEM – Centralized Security Monitoring

A hands-on Security Information and Event Management (SIEM) lab using **Wazuh**, **Ubuntu**, and **Kali Linux** to demonstrate centralized endpoint monitoring, File Integrity Monitoring (FIM), Security Configuration Assessment (SCA), and SSH security event detection.

## Project Overview

This project focuses on deploying and testing a centralized security monitoring environment using Wazuh.

The Wazuh Manager was configured on an Ubuntu server, while a Kali Linux machine was enrolled as a monitored Wazuh agent. The environment was used to observe endpoint activity, detect file integrity changes, assess security configurations, and monitor suspicious SSH authentication attempts.

The lab demonstrates practical experience with SIEM monitoring, endpoint security, security event analysis, and basic security posture assessment.

## Objectives

- Set up a Wazuh centralized monitoring environment.
- Register and connect a Kali Linux endpoint as a Wazuh agent.
- Monitor endpoint activity using File Integrity Monitoring.
- Detect file changes through Wazuh FIM events.
- Perform Security Configuration Assessment on Unix-based systems.
- Simulate repeated SSH authentication failures.
- Observe and investigate SSH-related security events in Wazuh.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Wazuh |
| Manager Operating System | Ubuntu |
| Monitored Endpoint | Kali Linux 2024.3 |
| Wazuh Agent Version | 4.7.5 |
| Manager IP | 192.168.42.134 |
| Kali Agent IP | 192.168.42.131 |
| Monitoring Features | FIM, SCA, Security Events |
| Attack Simulation | SSH authentication failures |

## Architecture

The lab follows a centralized monitoring model:

1. Wazuh Manager runs on the Ubuntu server.
2. Kali Linux is enrolled as a Wazuh agent.
3. The agent forwards endpoint security information to the manager.
4. Wazuh analyzes and displays security events.
5. FIM monitors configured paths for file changes.
6. SCA evaluates system security configuration.
7. SSH authentication attempts are simulated and investigated through Wazuh security events.

## Implementation

### 1. Wazuh Agent Registration

The Kali Linux endpoint was registered with the Wazuh Manager.

The agent control utility confirmed that the Kali agent was active and connected.

![Wazuh Agent Registration](screenshot/1.wazuh-agent-registration.png)

### 2. Wazuh Agent Dashboard

The Wazuh dashboard displayed the connected Kali endpoint.

The dashboard showed one active agent, zero disconnected agents, and 100% agent coverage at the time of the screenshot.

![Wazuh Agent Dashboard](screenshot/2-wazuh-agent-dashboard.png)

### 3. File Integrity Monitoring (FIM)

File operations were performed on the Kali endpoint in a dedicated test directory.

The test included:
- Creating a test directory.
- Creating a file.
- Modifying the file.
- Deleting the file.

These operations were used to test file integrity monitoring.

![FIM Test Operations](screenshot/3.fim-test-operations.png)

### 4. FIM Event Detection

Wazuh detected a file addition event on the monitored Kali endpoint.

The captured event identified the file path:

`/home/kali/wazuh-test/abc.txt`

The event was categorized as `added` and appeared in the Wazuh integrity monitoring events.

![FIM File Detection](screenshot/4.fim-file-detection.png)

### 5. Security Configuration Assessment (SCA)

A Unix-based system audit was performed using Wazuh Security Configuration Assessment.

The captured assessment reported:

| Result | Count |
|---|---:|
| Passed | 3 |
| Failed | 13 |
| Not Applicable | 7 |
| Total Checks | 23 |
| Assessment Score | 18% |

Several SSH hardening checks were marked as failed. These results provided visibility into security configuration weaknesses that could be investigated and remediated.

![Security Configuration Assessment](screenshot/5.security-configuration-assessment.png)

### 6. SSH Authentication Attack Simulation

Repeated SSH login attempts were generated from the Ubuntu environment against the Kali endpoint using a nonexistent username.

The attempts resulted in repeated authentication failures.

This simulation was performed in the isolated lab environment to generate security events for monitoring.

![SSH Attack Simulation](screenshot/6.ssh-attack-simulation.png)

### 7. SSH Security Event Detection

Wazuh displayed security events associated with the SSH authentication tests.

Observed event descriptions included:

- Attempt to log in using a non-existent user.
- SSH authentication failed.
- PAM user login failed.
- User missed the password more than one time.

The captured dashboard displayed 11 hits for the selected time range.

![SSH Security Events](screenshot/7.ssh-security-events.png)

## Key Results

- Successfully enrolled a Kali Linux endpoint with the Wazuh Manager.
- Confirmed active agent connectivity through the Wazuh dashboard and agent control utility.
- Demonstrated file integrity monitoring and captured a file-added event.
- Completed a Security Configuration Assessment with 23 checks.
- Generated repeated SSH authentication failures in a controlled lab.
- Observed SSH-related security events in the Wazuh dashboard.

## Technology Stack

- Wazuh SIEM
- Ubuntu Linux
- Kali Linux
- File Integrity Monitoring (FIM)
- Security Configuration Assessment (SCA)
- SSH
- MITRE ATT&CK concepts

## Repository Structure

```text
wazuh-centralized-security-monitoring/
├── README.md
├── screenshots/
├── documentation/
│   ├── architecture.md
│   ├── installation.md
│   ├── agent-configuration.md
│   ├── file-integrity-monitoring.md
│   ├── security-configuration-assessment.md
│   └── ssh-attack-detection.md
└── .gitignore
```

## Limitations and Future Improvements

This repository documents the functionality demonstrated during the lab.

Potential future improvements include:

- Expanding FIM validation to capture and document modification and deletion alerts.
- Improving SSH detection rules and alert investigation workflows.
- Remediating failed SCA checks and performing a follow-up assessment.
- Configuring and validating automated incident response.
- Improving deployment documentation and testing the environment from a clean installation.

Automated response and IP blocking are not claimed as completed features in this lab.

