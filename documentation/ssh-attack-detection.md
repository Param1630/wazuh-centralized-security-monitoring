
# SSH Authentication Attack Simulation and Detection

## Overview

A controlled SSH authentication test was performed to generate failed login events and observe how Wazuh reported suspicious authentication activity.

The test was conducted within the isolated lab environment.

## Lab Systems

| System | Role | IP Address |
|---|---|---|
| Ubuntu | SSH test source | 192.168.42.134 |
| Kali Linux | SSH target and monitored endpoint | 192.168.42.131 |

## Attack Simulation

Repeated SSH login attempts were generated using a nonexistent username.

The captured command was:

```bash
for i in {1..10}; do
    ssh wronguser@192.168.42.131
done
```

The attempts resulted in repeated authentication failures and permission-denied messages.

## Wazuh Event Monitoring

The Wazuh Security Events dashboard displayed SSH-related events associated with the test.

Observed event descriptions included:

- `sshd: Attempt to login using a non-existent user`
- `sshd: authentication failed.`
- `PAM: User login failed.`
- `syslog: User missed the password more than one time`

The captured dashboard displayed 11 hits for the selected time range.

## Analysis

The observed events demonstrate that Wazuh collected and displayed authentication-related security events from the monitored endpoint.

Repeated failures and attempts involving nonexistent usernames are useful indicators for security investigation.

An analyst can use these events to investigate the source, timing, target account, and frequency of authentication failures.

## MITRE ATT&CK Context

The activity is relevant to the MITRE ATT&CK credential access category, particularly brute-force-related behavior.

The lab demonstrates monitoring of authentication failures rather than a complete adversary simulation or successful account compromise.

## Result

The SSH testing generated authentication failures, and corresponding SSH-related security events were visible in the Wazuh dashboard.

## Future Improvements

- Configure and validate more specific authentication detection rules.
- Investigate alert severity and rule details.
- Test additional controlled authentication scenarios.
- Document event timelines and source attribution.
- Evaluate automated response in a separate controlled test.
