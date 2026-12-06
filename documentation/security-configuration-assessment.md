
# Security Configuration Assessment (SCA)

## Overview

Wazuh Security Configuration Assessment was used to evaluate the security configuration of the monitored Unix-based system.

The assessment provides visibility into configuration weaknesses and security hardening recommendations.

## Assessment Results

The captured Wazuh assessment reported the following results:

| Metric | Result |
|---|---:|
| Total Checks | 23 |
| Passed | 3 |
| Failed | 13 |
| Not Applicable | 7 |
| Score | 18% |

## Observed SSH Hardening Checks

The assessment displayed several failed SSH-related checks, including:

- SSH protocol should be set to version 2.
- Root account should not be able to log in.
- Public key authentication configuration.
- Password authentication should be disabled.
- Empty passwords should not be allowed.
- Rhosts or shosts should not be used for authentication.

The checks referenced the SSH daemon configuration file:

`/etc/ssh/sshd_config`

## Analysis

The assessment identified multiple configuration settings that required further investigation.

A failed check indicates that the evaluated configuration did not satisfy the corresponding security recommendation at the time of the scan. It does not automatically mean that the system was compromised.

## Result

The SCA scan completed successfully and provided a security posture assessment with an overall score of 18%.

The results can be used to prioritize hardening actions and validate improvements through subsequent scans.

## Future Improvements

- Investigate each failed check.
- Apply appropriate SSH hardening measures.
- Review configuration changes for service impact.
- Run SCA again to measure improvements.
- Maintain evidence of before-and-after assessment results.
