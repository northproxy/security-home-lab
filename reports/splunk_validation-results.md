# Splunk Ingestion and Detection Validation Results

## Project

Security Home Lab — Windows Detection Engineering with Sysmon and Splunk

## Validation Objective

This report documents the Splunk ingestion and detection-validation layer of the Security Home Lab.

The purpose of this validation was to confirm that Windows and Sysmon telemetry was successfully forwarded to Splunk, stored in the `windows` index, parsed with SPL, and matched by the implemented detection searches.

```text
Windows Activity
        |
        v
Sysmon Telemetry
        |
        v
Windows Event Log
        |
        v
Splunk Universal Forwarder
        |
        v
Splunk index=windows
        |
        v
SPL Detection Search
        |
        v
Detection Result and Evidence
```

This report focuses on:

- Windows event ingestion;
- Sysmon event availability;
- data-source coverage;
- SPL field extraction;
- detection search results;
- evidence collection.

Alert-trigger validation is documented separately.

---

## 1. Validation Environment

| Component | Role |
|---|---|
| Windows 11 Endpoint | Generates endpoint activity |
| Sysmon | Collects process, network, registry, file, and DNS telemetry |
| Splunk Universal Forwarder | Sends Windows and Sysmon events |
| Splunk Enterprise | Stores, searches, and analyzes events |
| Splunk Index | `windows` |
| Oracle VirtualBox | Provides the isolated lab environment |
| Validation Method | Controlled test activity and SPL verification |

## Related Validation Reports

- [Sysmon Telemetry Validation](sysmon_validation-results.md)
- [Alert Validation](alerts_validation-results.md)

---

## 2. Test Summary

| Test ID | Test Name | Event ID | MITRE ATT&CK | Result |
|---|---|---:|---|---|
| VAL-01 | Windows Index Ingestion | N/A | N/A | PASS |
| VAL-02 | Sysmon Event Distribution | Multiple | N/A | PASS |
| VAL-03 | Whoami Execution | 1 | T1033 | PASS |
| VAL-04 | Registry Run Key Modification | 13 | T1547.001 | PASS |
| VAL-05 | PowerShell DNS Query | 22 | T1071.004 | PASS |
| VAL-06 | PowerShell Network Connection | 3 | T1071 | PASS |
| VAL-07 | Windows Data Source Overview | N/A | N/A | PASS |

Overall result:

```text
7 of 7 Splunk validation tests completed successfully
```

---

## 3. Detailed Results

### VAL-01 — Windows Index Ingestion

**Objective:** Confirm that Windows events are received and stored in Splunk.

**SPL query:**

```spl
index=windows
```

**Observed result:**

- More than 13,000 events were returned during the selected 24-hour period.
- Events included timestamps, host information, source, and sourcetype.
- Windows Application, Security, System, and Sysmon events were visible.

Event counts are time-dependent and may differ between screenshots because the searches were executed at different times.

**Validation:**

- [x] `index=windows` is available
- [x] Events are searchable
- [x] Multiple event sources are present
- [x] Host and time context are available

**Result:** PASS

**Evidence:**

- `screenshots/splunk/01-index-windows-overview.png`

---

### VAL-02 — Sysmon Event Distribution

**Objective:** Confirm that required Sysmon Event IDs are ingested into Splunk.

**SPL query:**

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| stats count as Events by "Event.System.EventID"
| rename "Event.System.EventID" as "Sysmon Event ID"
| sort -Events
```

**Observed result:**

The search returned multiple Sysmon event categories, including:

| Sysmon Event ID | Description |
|---:|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 4 | Sysmon Service State Change |
| 5 | Process Termination |
| 8 | CreateRemoteThread |
| 11 | File Creation |
| 12 | Registry Object Create/Delete |
| 13 | Registry Value Set |
| 22 | DNS Query |
| 255 | Sysmon Diagnostic/Error |

Exact event counts depend on the selected time range and current lab activity.

**Validation:**

- [x] Event ID 1 is present
- [x] Event ID 3 is present
- [x] Event ID 11 is present
- [x] Event ID 13 is present
- [x] Event ID 22 is present
- [x] Additional Sysmon telemetry is available

**Result:** PASS

**Evidence:**

- `screenshots/splunk/02-sysmon-event-distribution.png`

---

### VAL-03 — Whoami Execution Detection

**Objective:** Detect execution of `whoami.exe`.

**Test activity:**

```powershell
whoami
```

**Expected telemetry:**

```text
Sysmon Event ID 1 — Process Creation
```

**SPL query:**

```spl
index=windows "whoami.exe" "<EventID>1</EventID>"
| rex field=_raw "<Data Name=['"]Image['"]>(?<Image>[^<]+)"
| rex field=_raw "<Data Name=['"]CommandLine['"]>(?<CommandLine>[^<]+)"
| rex field=_raw "<Data Name=['"]User['"]>(?<User>[^<]+)"
| rex field=_raw "<Data Name=['"]ParentImage['"]>(?<ParentImage>[^<]+)"
| table _time host User Image CommandLine ParentImage
| sort -_time
```

**Observed result:**

- Matching Event ID 1 records were returned.
- Process image: `C:\Windows\System32\whoami.exe`
- Parent process: Windows PowerShell
- User and host context were available.
- Command-line and parent-process fields were extracted successfully.

**MITRE ATT&CK:**

```text
T1033 — System Owner/User Discovery
Tactic: Discovery
```

**Validation:**

- [x] Event ID 1 indexed in Splunk
- [x] Process image extracted
- [x] Command line extracted
- [x] Parent process extracted
- [x] User and host context available
- [x] Detection search matched expected activity

**Result:** PASS

**Evidence:**

- General validation result: `screenshots/splunk/03-whoami-detection-result.png`
- Refined detection result: `screenshots/splunk/whoami-detection-results.png`

---

### VAL-04 — Registry Run Key Modification

**Objective:** Detect a Registry Run Key modification used as a controlled persistence test.

**Test activity:**

```powershell
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" `
  /v SecurityLabTest `
  /t REG_SZ `
  /d "notepad.exe" `
  /f
```

**Expected telemetry:**

```text
Sysmon Event ID 13 — Registry Value Set
```

**SPL query:**

```spl
index=windows "SecurityLabTest" "<EventID>13</EventID>"
| rex field=_raw "<EventID>(?<EventID>\d+)</EventID>"
| rex field=_raw "<Data Name=['"]Image['"]>(?<Image>[^<]+)"
| rex field=_raw "<Data Name=['"]TargetObject['"]>(?<TargetObject>[^<]+)"
| rex field=_raw "<Data Name=['"]Details['"]>(?<Details>[^<]+)"
| rex field=_raw "<Data Name=['"]User['"]>(?<User>[^<]+)"
| table _time host EventID User Image TargetObject Details
| sort -_time
| rename host as Host
         TargetObject as "Registry Path"
         Details as "Registry Value"
```

**Observed result:**

- Matching Event ID 13 records were returned.
- Registry value name: `SecurityLabTest`
- Registry location: `CurrentVersion\Run`
- Registry data: `notepad.exe`
- Initiating processes included `reg.exe` and PowerShell.
- User and host context were available.

**MITRE ATT&CK:**

```text
T1547.001 — Registry Run Keys / Startup Folder
Tactic: Persistence
```

**Validation:**

- [x] Event ID 13 indexed in Splunk
- [x] Registry path extracted
- [x] Registry value extracted
- [x] Initiating process identified
- [x] User and host context available
- [x] Detection search matched the controlled test artifact

**Result:** PASS

**Evidence:**

- General validation result: `screenshots/splunk/04-registry-run-key-result.png`
- Refined detection result: `screenshots/splunk/registry-run-key-detection-results.png`

**Cleanup:**

The `SecurityLabTest` Registry value was removed after validation.

---

### VAL-05 — PowerShell DNS Query

**Objective:** Detect DNS activity initiated by PowerShell.

**Test activity:**

```powershell
Resolve-DnsName example.com
```

**Expected telemetry:**

```text
Sysmon Event ID 22 — DNS Query
```

**SPL query:**

```spl
index=windows "example.com" "<EventID>22</EventID>"
| rex field=_raw "<Data Name=['"]Image['"]>(?<Image>[^<]+)"
| rex field=_raw "<Data Name=['"]QueryName['"]>(?<QueryName>[^<]+)"
| rex field=_raw "<Data Name=['"]QueryResults['"]>(?<QueryResults>[^<]+)"
| rex field=_raw "<Data Name=['"]ProcessId['"]>(?<ProcessId>[^<]+)"
| rex field=_raw "<Data Name=['"]User['"]>(?<User>[^<]+)"
| table _time host User Image ProcessId QueryName QueryResults
| sort -_time
```

**Observed result:**

- Matching Event ID 22 records were returned.
- Process: PowerShell
- Query name: `example.com`
- Query results included IPv4 and IPv6 addresses.
- Process ID, user, and host context were available.

**MITRE ATT&CK:**

```text
T1071.004 — Application Layer Protocol: DNS
Tactic: Command and Control
```

**Validation:**

- [x] Event ID 22 indexed in Splunk
- [x] PowerShell process identified
- [x] Query name extracted
- [x] Query results extracted
- [x] Process, user, and host context available
- [x] Detection search matched expected DNS activity

**Result:** PASS

**Evidence:**

- General validation result: `screenshots/splunk/05-powershell-dns-result.png`
- Refined detection result: `screenshots/splunk/powershell-dns-detection-results.png`

---

### VAL-06 — PowerShell Network Connection

**Objective:** Detect outbound network connections initiated by PowerShell.

**Test activity:**

```powershell
Invoke-WebRequest -Uri "https://example.com" -UseBasicParsing
```

**Expected telemetry:**

```text
Sysmon Event ID 3 — Network Connection
```

**SPL query:**

```spl
index=windows "<EventID>3</EventID>"
| rex field=_raw "<Data Name=['"]Image['"]>(?<Image>[^<]+)"
| rex field=_raw "<Data Name=['"]Protocol['"]>(?<Protocol>[^<]+)"
| rex field=_raw "<Data Name=['"]SourceIp['"]>(?<SourceIp>[^<]+)"
| rex field=_raw "<Data Name=['"]DestinationIp['"]>(?<DestinationIp>[^<]+)"
| rex field=_raw "<Data Name=['"]DestinationPort['"]>(?<DestinationPort>[^<]+)"
| rex field=_raw "<Data Name=['"]User['"]>(?<User>[^<]+)"
| search Image="*\powershell.exe"
| table _time host User Image Protocol SourceIp DestinationIp DestinationPort
| sort -_time
```

**Observed result:**

- Multiple outbound PowerShell network events were returned.
- Destination IP addresses were extracted.
- Destination port: `443`
- Protocol: `tcp`
- User and host context were available.
- `DestinationHostname` was not populated in the observed events, but the destination IP, port, protocol, and source process were sufficient to validate the connection.

**MITRE ATT&CK:**

```text
T1071 — Application Layer Protocol
Tactic: Command and Control
```

**Validation:**

- [x] Event ID 3 indexed in Splunk
- [x] PowerShell process identified
- [x] Destination IP extracted
- [x] Destination port extracted
- [x] Protocol extracted
- [x] User and host context available
- [x] Detection search matched expected network activity

**Result:** PASS

**Evidence:**

- General validation result: `screenshots/splunk/06-powershell-network-result.png`
- Refined detection result: `screenshots/splunk/powershell-network-detection-results.png`

---

### VAL-07 — Windows Data Source Overview

**Objective:** Confirm that all configured Windows log sources are received by Splunk.

**SPL query:**

```spl
index=windows
| stats count as Events by source
| rename source as "Data Source"
| sort -Events
```

**Observed result:**

The following sources were present:

- `WinEventLog:Security`
- `WinEventLog:Microsoft-Windows-Sysmon/Operational`
- `WinEventLog:System`
- `WinEventLog:Application`

All sources were stored in:

```text
index=windows
```

Exact event totals vary depending on the selected time range.

**Validation:**

- [x] Windows Security log received
- [x] Sysmon Operational log received
- [x] Windows System log received
- [x] Windows Application log received
- [x] All configured sources stored in `index=windows`

**Result:** PASS

**Evidence:**

- `screenshots/splunk/07-data-sources-overview.png`

---

## 4. End-to-End Splunk Validation

The following Splunk workflow was successfully confirmed:

```text
1. Controlled activity was executed on the Windows endpoint
2. Sysmon generated the expected event
3. Windows Event Log stored the event
4. Splunk Universal Forwarder transmitted the event
5. Splunk indexed the event in index=windows
6. SPL searches identified the activity
7. Relevant fields were extracted
8. Detection results were documented as evidence
```

All four implemented detection searches passed Splunk validation.

---

## 5. Detection Coverage

| Detection | Data Source | Event ID | MITRE ATT&CK | Status |
|---|---|---:|---|---|
| Whoami Execution | Sysmon | 1 | T1033 | PASS |
| Registry Run Key Modification | Sysmon | 13 | T1547.001 | PASS |
| PowerShell DNS Query | Sysmon | 22 | T1071.004 | PASS |
| PowerShell Network Connection | Sysmon | 3 | T1071 | PASS |

---

## 6. Evidence Index

| Evidence File | Validation Area |
|---|---|
| `screenshots/splunk/01-index-windows-overview.png` | Windows event ingestion |
| `screenshots/splunk/02-sysmon-event-distribution.png` | Sysmon Event ID coverage |
| `screenshots/splunk/03-whoami-detection-result.png` | Initial Whoami validation |
| `screenshots/splunk/04-registry-run-key-result.png` | Initial Registry Run Key validation |
| `screenshots/splunk/05-powershell-dns-result.png` | Initial PowerShell DNS validation |
| `screenshots/splunk/06-powershell-network-result.png` | Initial PowerShell network validation |
| `screenshots/splunk/07-data-sources-overview.png` | Windows data-source coverage |
| `screenshots/splunk/whoami-detection-results.png` | Refined Whoami detection search |
| `screenshots/splunk/registry-run-key-detection-results.png` | Refined Registry Run Key detection search |
| `screenshots/splunk/powershell-dns-detection-results.png` | Refined PowerShell DNS detection search |
| `screenshots/splunk/powershell-network-detection-results.png` | Refined PowerShell network detection search |

---

## 7. Limitations

The validation was performed in a controlled educational environment.

Current limitations:

1. A limited number of endpoints are monitored.
2. Test activity was known and intentionally generated.
3. Some field extraction relies on `rex`.
4. Event counts vary depending on the selected Splunk time range.
5. No threat-intelligence enrichment is implemented.
6. No automated response workflow is implemented.
7. Enterprise-scale false-positive tuning has not been completed.
8. MITRE ATT&CK coverage is currently limited to four techniques.
9. Some observed network events did not populate `DestinationHostname`.

These limitations define the current project maturity and do not invalidate the successful ingestion and detection tests.

---

## 8. Recommended Improvements

Future Splunk improvements:

- normalize Sysmon fields with `props.conf` and `transforms.conf`;
- reduce dependence on repeated `rex` extraction;
- create reusable field-extraction macros;
- standardize field names across detection searches;
- tune search time windows;
- add dashboards for detection coverage and event trends;
- add risk scoring and enrichment;
- expand detection coverage;
- validate searches against additional endpoints.

---

## 9. Final Status

| Area | Status |
|---|---|
| Windows log collection | PASS |
| Sysmon collection | PASS |
| Splunk ingestion | PASS |
| Data-source coverage | PASS |
| SPL detection logic | PASS |
| Field extraction | PASS |
| MITRE ATT&CK mapping | PASS |
| Evidence collection | PASS |
| End-to-end Splunk validation | PASS |

Final result:

```text
OVERALL SPLUNK VALIDATION: PASS
```

The Security Home Lab successfully demonstrates the following Splunk workflow:

```text
Telemetry
    |
    v
Collection
    |
    v
SIEM Ingestion
    |
    v
SPL Detection
    |
    v
Validation
    |
    v
Evidence
```
