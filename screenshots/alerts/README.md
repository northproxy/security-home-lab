# Alert Validation Evidence

This directory contains screenshots confirming that the implemented
Splunk detections successfully generated alerts during controlled tests.

## Evidence

| Alert | Test activity | Telemetry | MITRE ATT&CK | Screenshot |
|---|---|---|---|---|
| Whoami Execution | `whoami` | Sysmon Event ID 1 | T1033 | [View](whoami-alert-triggered.png) |
| Registry Run Key Modification | Test Run Key value | Sysmon Event ID 13 | T1547.001 | [View](registry-run-key-alert-triggered.png) |
| PowerShell DNS Query | `Resolve-DnsName example.com` | Sysmon Event ID 22 | T1071.004 | [View](powershell-dns-alert-triggered.png) |
| PowerShell Network Connection | `Invoke-WebRequest https://example.com` | Sysmon Event ID 3 | T1071 | [View](powershell-network-alert-triggered.png) |

## Validation Method

Each validation followed the same process:

1. Generate controlled activity on the Windows endpoint.
2. Confirm the corresponding Sysmon event.
3. Confirm ingestion into the Splunk `windows` index.
4. Validate the SPL detection search.
5. Confirm the alert in Splunk Triggered Alerts.
6. Remove test artifacts where applicable.

All tests were performed inside an isolated virtual lab environment.