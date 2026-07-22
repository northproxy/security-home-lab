# Splunk Search and Detection Evidence

This directory contains screenshots confirming that Windows and Sysmon
telemetry was successfully ingested into Splunk and that the implemented
SPL searches returned the expected detection results.

## Evidence

| Evidence | SPL purpose | Validation result | Screenshot |
|---|---|---|---|
| Windows index overview | Confirm that events are available in `index=windows` | Windows events are present and searchable in Splunk | [View](01-index-windows-overview.png) |
| Sysmon event distribution | Count Sysmon events by Event ID | Event IDs 1, 3, 11, 13, 22, and additional telemetry are visible | [View](02-sysmon-event-distribution.png) |
| Whoami detection result | Detect execution of `whoami.exe` | Event ID 1 results include image, command line, user, and parent process | [View](03-whoami-detection-result.png) |
| Registry Run Key result | Detect the `SecurityLabTest` Run Key modification | Event ID 13 results include registry path, process, user, and value | [View](04-registry-run-key-result.png) |
| PowerShell DNS result | Detect PowerShell DNS activity for `example.com` | Event ID 22 result includes process, query name, query results, and process ID | [View](05-powershell-dns-result.png) |
| PowerShell network result | Detect outbound network connections from PowerShell | Event ID 3 results include destination IP, destination port, protocol, and process | [View](06-powershell-network-result.png) |
| Data sources overview | Count events by Splunk source | Security, Sysmon Operational, System, and Application logs are ingested | [View](07-data-sources-overview.png) |

## Final Detection Search Evidence

The following screenshots show the refined SPL searches used for the
documented detection use cases.

| Detection | Sysmon event | MITRE ATT&CK | Screenshot |
|---|---|---|---|
| Whoami Execution | Event ID 1 | T1033 — System Owner/User Discovery | [View](whoami-detection-results.png) |
| Registry Run Key Modification | Event ID 13 | T1547.001 — Registry Run Keys / Startup Folder | [View](registry-run-key-detection-results.png) |
| PowerShell DNS Query | Event ID 22 | T1071.004 — Application Layer Protocol: DNS | [View](powershell-dns-detection-results.png) |
| PowerShell Network Connection | Event ID 3 | T1071 — Application Layer Protocol | [View](powershell-network-detection-results.png) |

## Validated Data Sources

The Splunk source overview confirms ingestion from:

- `WinEventLog:Security`
- `WinEventLog:Microsoft-Windows-Sysmon/Operational`
- `WinEventLog:System`
- `WinEventLog:Application`

All events are stored in:

```spl
index=windows
```

## Detection Validation Method

Each Splunk validation followed the same process:

1. Generate controlled activity on the Windows endpoint.
2. Confirm that Sysmon generated the expected event.
3. Confirm ingestion into the Splunk `windows` index.
4. Run the corresponding SPL detection search.
5. Extract and review the relevant fields.
6. Confirm that the expected event appears in the result table.
7. Compare the result with the documented detection use case.
8. Remove test artifacts where applicable.

## Validated Detection Fields

### Whoami Execution

Reviewed fields:

- `_time`
- `host`
- `User`
- `Image`
- `CommandLine`
- `ParentImage`

### Registry Run Key Modification

Reviewed fields:

- `_time`
- `host`
- `Image`
- `TargetObject`
- `Details`

### PowerShell DNS Query

Reviewed fields:

- `_time`
- `host`
- `Image`
- `QueryName`
- `QueryResults`

### PowerShell Network Connection

Reviewed fields:

- `_time`
- `host`
- `Image`
- `Protocol`
- `SourceIp`
- `DestinationIp`
- `DestinationPort`

## Notes

- All searches were executed in the isolated Security Home Lab.
- The screenshots show successful data ingestion and SPL query validation.
- Event counts depend on the selected Splunk time range and current lab activity.
- The Run Key value `SecurityLabTest` was created only for controlled validation and should be removed after testing.
- Before publishing, verify that screenshots do not expose credentials, tokens, private data, or unrelated host information.
