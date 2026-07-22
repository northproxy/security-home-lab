# Sysmon Telemetry Evidence

This directory contains screenshots confirming that Sysmon is installed,
running, correctly configured, and generating the endpoint telemetry used
by the Security Home Lab detections.

## Evidence

| Evidence | Validation activity | Sysmon event or component | Detection relevance | Screenshot |
|---|---|---|---|---|
| Sysmon service status | `sc query Sysmon64` | Sysmon64 service running | Confirms that Sysmon is active on the Windows endpoint | [View](sysmon-service-running.jpg) |
| Active Sysmon configuration | `Sysmon64.exe -c` | Loaded Sysmon configuration | Confirms enabled hashing, network connection, registry, and DNS telemetry | [View](sysmon-config-active.jpg) |
| Whoami process creation | `whoami` executed from PowerShell | Event ID 1 — Process Create | Supports the Whoami Execution detection mapped to T1033 | [View](event-id-1-whoami.jpg) |
| PowerShell network connection | PowerShell outbound HTTPS connection | Event ID 3 — Network Connection | Supports the PowerShell Network Connection detection mapped to T1071 | [View](event-id-3-powershell-network.jpg) |
| Registry Run Key modification | Test value added to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Event ID 13 — Registry Value Set | Supports the Registry Run Key detection mapped to T1547.001 | [View](event-id-13-registry-run-key.jpg) |
| PowerShell DNS query | PowerShell resolved `example.com` | Event ID 22 — DNS Query | Supports the PowerShell DNS Query detection mapped to T1071.004 | [View](event-id-22-powershell-dns.jpg) |

## Observed Telemetry

The screenshots demonstrate collection of the following Sysmon data:

- Process image and command line
- Parent process and parent command line
- User and computer context
- Process GUID and Process ID
- File hashes
- Source and destination network details
- Registry target object and written value
- DNS query name and results

## Validation Method

Each telemetry validation followed the same process:

1. Confirm that the Sysmon64 service is running.
2. Confirm that the intended Sysmon configuration is loaded.
3. Generate controlled activity on the Windows endpoint.
4. Open the corresponding event in the Sysmon Operational log.
5. Verify the event ID and relevant fields.
6. Confirm that the event supports the related detection use case.
7. Remove test artifacts where applicable.

## Event Log Location

```text
Event Viewer
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── Sysmon
                └── Operational
```

## Detection Mapping

| Sysmon Event ID | Telemetry | Detection | MITRE ATT&CK |
|---|---|---|---|
| 1 | Process creation | Whoami Execution | T1033 — System Owner/User Discovery |
| 3 | Network connection | PowerShell Network Connection | T1071 — Application Layer Protocol |
| 13 | Registry value modification | Registry Run Key Modification | T1547.001 — Registry Run Keys / Startup Folder |
| 22 | DNS query | PowerShell DNS Query | T1071.004 — Application Layer Protocol: DNS |

## Notes

- All validation activity was performed inside an isolated virtual lab environment.
- The Registry Run Key entry was created only for testing and should be removed after validation.
- Hostnames, usernames, IP addresses, and timestamps visible in screenshots are lab-specific evidence.
- Before publishing, verify that screenshots do not expose credentials, tokens, private paths, or unrelated personal data.
