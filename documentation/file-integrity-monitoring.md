
# File Integrity Monitoring (FIM)

## Overview

File Integrity Monitoring was tested on the Kali Linux endpoint to observe file activity in a monitored directory.

FIM provides visibility into changes affecting monitored files and directories, helping identify potentially unauthorized modifications.

## Test Environment

Test directory:

`/home/kali/wazuh-test`

Test file:

`/home/kali/wazuh-test/test1.txt`

A separate captured Wazuh event showed the path:

`/home/kali/wazuh-test/abc.txt`

## Test Operations

The following operations were performed on the Kali endpoint:

1. Created a test directory.
2. Created a test file.
3. Appended additional content to the file.
4. Deleted the test file.

The terminal screenshot records these test operations.

## Detection Evidence

The Wazuh Integrity Monitoring Events view displayed one captured event.

| Field | Observed Value |
|---|---|
| Event Type | added |
| File Path | /home/kali/wazuh-test/abc.txt |
| Rule ID | 554 |
| Rule Level | 5 |

The event confirmed that Wazuh detected a file addition in the monitored environment.

## Result

The FIM test demonstrated that Wazuh could identify and report a file addition event on the Kali endpoint.

The available screenshot does not independently establish that the modification and deletion operations generated corresponding alerts.

## Future Improvements

- Capture separate events for file creation, modification, and deletion.
- Validate monitored directory configuration.
- Test monitoring of additional sensitive directories.
- Investigate file change events using timestamps and event details.
