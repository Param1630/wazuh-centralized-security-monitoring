
# Wazuh Installation and Lab Setup

## Overview

The lab was configured using an Ubuntu system hosting the Wazuh Manager environment and a Kali Linux system acting as a monitored endpoint.

The Wazuh web interface was accessed through a browser using the Ubuntu server's lab IP address.

## Lab Systems

| System | Purpose |
|---|---|
| Ubuntu | Wazuh Manager host |
| Kali Linux | Endpoint monitored by Wazuh |
| Wazuh Dashboard | Central monitoring interface |

## Network Configuration

| System | Lab IP |
|---|---|
| Ubuntu Server | 192.168.42.134 |
| Kali Linux | 192.168.42.131 |

## Installation Workflow

The lab setup involved the following stages:

1. Preparing the Ubuntu environment.
2. Deploying the Wazuh Manager environment.
3. Accessing the Wazuh dashboard.
4. Preparing the Kali Linux endpoint.
5. Enrolling the Kali endpoint with the Wazuh Manager.
6. Confirming agent connectivity.
7. Testing endpoint monitoring capabilities.

## Dashboard Access

The Wazuh dashboard was accessed through the Ubuntu server's IP address in a web browser.

The captured lab interface was available at:

`https://192.168.42.134`

The actual service and port configuration should be checked against the original deployment before reproducing this setup.

## Validation

The installation and connectivity were validated through:

- Successful dashboard access.
- Agent listing through the Wazuh agent control utility.
- Active Kali agent status.
- Visibility of endpoint security events.

## Reproducibility Note

The original installation involved a container-based environment and configuration troubleshooting. The exact Docker Compose file, image tags, certificates, and installation commands are not included because they have not yet been independently verified.

This document records the confirmed environment and validation steps rather than presenting unverified commands as a reproducible installation guide.
