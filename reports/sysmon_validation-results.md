# Sysmon Telemetry Validation Results

## Project

Security Home Lab — Windows Detection Engineering with Sysmon and Splunk

## Validation Objective

This report documents the endpoint telemetry validation layer of the Security Home Lab.

The purpose of this validation was to confirm that controlled Windows activity generated the expected Sysmon events, that the required event fields were present in the Sysmon Operational log, and that the telemetry was suitable for forwarding to Splunk and use in the documented detection use cases.

```text
Controlled Test Activity
        |
        v
Sysmon Telemetry
        |
        v
Sysmon Operational Log
        |
        v
Required Event Fields
        |
        v
Screenshot Evidence
        |
        v
Detection Readiness
```

The following Sysmon scenarios were validated:

1. Whoami Process Creation
2. PowerShell Network Connection
3. Registry Run Key Modification
4. PowerShell DNS Query

All tests were performed in an isolated virtual lab environment.

---

## 1. Validation Environment

| Component | Role |
|---|---|
| Windows 11 Endpoint | Generates controlled endpoint activity |
| Sysmon | Collects endpoint telemetry |
| Sysmon Operational Log | Stores Sysmon events |
| Splunk Universal Forwarder | Forwards Sysmon events to Splunk |
| Oracle VirtualBox | Provides the isolated virtual lab environment |

## Sysmon Event Log Location

```text
Event Viewer
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── Sysmon
                └── Operational
```

## Related Validation Reports

This report focuses only on the Sysmon endpoint telemetry layer.

Additional validation is documented separately:

- [Splunk Ingestion and Detection Validation](splunk_validation-results.md)
- [Alert Validation](alerts_validation-results.md)

---

## 2. Sysmon Service and Configuration Validation

Before generating test activity, the Sysmon installation and active configuration were verified.

### Service Status

Validation command:

```powershell
sc query Sysmon64
```

Observed result:

- The `Sysmon64` service was present.
- The service state was `RUNNING`.

Evidence:

- `screenshots/sysmon/sysmon-service-running.jpg`

### Active Configuration

Validation command:

```powershell
Sysmon64.exe -c
```

Observed result:

- Sysmon returned the active configuration.
- The configuration supported the telemetry required by the project.
- Process, network, Registry, and DNS monitoring were enabled for the documented scenarios.

Evidence:

- `screenshots/sysmon/sysmon-config-active.jpg`

### Result

```text
PASS
```

---

## 3. Validation Summary

| Test ID | Test Name | Sysmon Event ID | MITRE ATT&CK | Result |
|---|---|---:|---|---|
| SYSMON-01 | Whoami Process Creation | 1 | T1033 | PASS |
| SYSMON-02 | PowerShell Network Connection | 3 | T1071 | PASS |
| SYSMON-03 | Registry Run Key Modification | 13 | T1547.001 | PASS |
| SYSMON-04 | PowerShell DNS Query | 22 | T1071.004 | PASS |

Overall result:

```text
4 of 4 Sysmon telemetry scenarios validated successfully
```

---

## 4. Detailed Results

### SYSMON-01 — Whoami Process Creation

#### Objective

Validate that execution of `whoami.exe` generates a Sysmon Process Creation event with the fields required by the Whoami Execution detection.

#### Test Activity

```powershell
whoami
```

#### Expected Telemetry

```text
Sysmon Event ID 1 — Process Create
```

#### Observed Result

The Sysmon event contained:

- Event ID: `1`
- Event type: `Process Create`
- Image: `C:\Windows\System32\whoami.exe`
- Command line: `C:\WINDOWS\system32\whoami.exe`
- Parent image: `powershell.exe`
- User context: laboratory user account
- Process GUID
- Process ID
- Parent process information
- Process hashes

#### Validation

- [x] `whoami.exe` executed successfully
- [x] Sysmon Event ID 1 was generated
- [x] Process image was recorded
- [x] Command line was recorded
- [x] Parent process was recorded
- [x] User context was available
- [x] Process hashes were available

#### MITRE ATT&CK

```text
T1033 — System Owner/User Discovery
Tactic: Discovery
```

#### Evidence

- `screenshots/sysmon/event-id-1-whoami.jpg`

#### Result

```text
PASS
```

---

### SYSMON-02 — PowerShell Network Connection

#### Objective

Validate that an outbound network connection initiated by PowerShell generates a Sysmon Network Connection event with the fields required by the PowerShell Network Connection detection.

#### Test Activity

A PowerShell process initiated an outbound TCP connection over HTTPS.

Example:

```powershell
Invoke-WebRequest -Uri "https://example.com" -UseBasicParsing
```

#### Expected Telemetry

```text
Sysmon Event ID 3 — Network Connection
```

#### Observed Result

The Sysmon event contained:

- Event ID: `3`
- Event type: `Network connection detected`
- Image: `powershell.exe`
- Protocol: `tcp`
- Initiated: `true`
- Source IP address
- Source port
- Destination IP address
- Destination port: `443`
- Destination port name: `https`
- Process ID
- User context

#### Validation

- [x] PowerShell initiated the outbound connection
- [x] Sysmon Event ID 3 was generated
- [x] Source and destination IP addresses were recorded
- [x] Destination port was recorded
- [x] Protocol was recorded
- [x] Process and user context were available

#### Validation Note

`DestinationHostname` was not populated in the observed event.

The destination IP address, destination port, protocol, and source process were sufficient to validate the network connection telemetry.

#### MITRE ATT&CK

```text
T1071 — Application Layer Protocol
Tactic: Command and Control
```

#### Evidence

- `screenshots/sysmon/event-id-3-powershell-network.jpg`

#### Result

```text
PASS
```

---

### SYSMON-03 — Registry Run Key Modification

#### Objective

Validate that modification of a Windows Registry Run Key generates a Sysmon Registry Value Set event with the fields required by the Registry Run Key Modification detection.

#### Test Activity

```powershell
New-ItemProperty `
  -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
  -Name "SecurityLabTest" `
  -Value "notepad.exe" `
  -PropertyType String `
  -Force
```

#### Expected Telemetry

```text
Sysmon Event ID 13 — Registry Value Set
```

#### Observed Result

The Sysmon event contained:

- Event ID: `13`
- Event type: `SetValue`
- Image: `powershell.exe`
- Target object: Registry Run Key path
- Value name: `SecurityLabTest`
- Details: `notepad.exe`
- User context: laboratory user account
- Process GUID
- Process ID

#### Validation

- [x] The controlled Registry value was created
- [x] Sysmon Event ID 13 was generated
- [x] The Registry path was recorded
- [x] The test value name was recorded
- [x] The configured value was recorded
- [x] The initiating process was identified
- [x] User context was available

#### MITRE ATT&CK

```text
T1547.001 — Registry Run Keys / Startup Folder
Tactic: Persistence
```

#### Evidence

- `screenshots/sysmon/event-id-13-registry-run-key.jpg`

#### Cleanup

The test Registry value was removed after validation.

Cleanup command:

```powershell
Remove-ItemProperty `
  -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
  -Name "SecurityLabTest"
```

Cleanup verification:

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

The `SecurityLabTest` value was no longer present after cleanup.

#### Configuration Note

The observed Sysmon event displayed the legacy rule name:

```text
T1060,RunKey
```

The project documentation uses the current MITRE ATT&CK mapping:

```text
T1547.001 — Registry Run Keys / Startup Folder
```

#### Result

```text
PASS
```

---

### SYSMON-04 — PowerShell DNS Query

#### Objective

Validate that a DNS query generated by PowerShell produces a Sysmon DNS Query event with the fields required by the PowerShell DNS Query detection.

#### Test Activity

```powershell
Resolve-DnsName example.com
```

#### Expected Telemetry

```text
Sysmon Event ID 22 — DNS Query
```

#### Observed Result

The Sysmon event contained:

- Event ID: `22`
- Event type: `DNS query`
- Query name: `example.com`
- Image: `powershell.exe`
- Query status: `0`
- Query results containing IPv4 and IPv6 addresses
- Process GUID
- Process ID
- User context

#### Validation

- [x] PowerShell performed the DNS query
- [x] Sysmon Event ID 22 was generated
- [x] Query name was recorded
- [x] Query results were recorded
- [x] Query status was recorded
- [x] Process and user context were available

#### MITRE ATT&CK

```text
T1071.004 — Application Layer Protocol: DNS
Tactic: Command and Control
```

#### Evidence

- `screenshots/sysmon/event-id-22-powershell-dns.jpg`

#### Result

```text
PASS
```

---

## 5. Observed Telemetry Coverage

The validation confirmed that the Sysmon endpoint layer provides the following telemetry:

| Telemetry Area | Validated Fields |
|---|---|
| Process creation | Image, command line, parent process, user, hashes |
| Network connection | Source IP, source port, destination IP, destination port, protocol, process |
| Registry modification | Target object, configured value, process, user |
| DNS query | Query name, query results, status, process, user |

This telemetry supports the four documented detection use cases.

---

## 6. Detection Mapping

| Detection | Sysmon Event ID | Telemetry | MITRE ATT&CK | Status |
|---|---:|---|---|---|
| Whoami Execution | 1 | Process creation | T1033 | PASS |
| PowerShell Network Connection | 3 | Network connection | T1071 | PASS |
| Registry Run Key Modification | 13 | Registry value modification | T1547.001 | PASS |
| PowerShell DNS Query | 22 | DNS query | T1071.004 | PASS |

---

## 7. Evidence Index

| Evidence File | Validation Area |
|---|---|
| `screenshots/sysmon/sysmon-service-running.jpg` | Sysmon service status |
| `screenshots/sysmon/sysmon-config-active.jpg` | Active Sysmon configuration |
| `screenshots/sysmon/event-id-1-whoami.jpg` | Process Creation telemetry |
| `screenshots/sysmon/event-id-3-powershell-network.jpg` | Network Connection telemetry |
| `screenshots/sysmon/event-id-13-registry-run-key.jpg` | Registry Value Set telemetry |
| `screenshots/sysmon/event-id-22-powershell-dns.jpg` | DNS Query telemetry |

---

## 8. Validation Limitations

The following limitations apply to this validation:

1. Validation was performed on one Windows endpoint.
2. Test activity was known and intentionally generated.
3. The tests confirm telemetry generation, not enterprise-scale event volume.
4. `DestinationHostname` was not populated in the observed Event ID 3 record.
5. The Registry event displayed a legacy ATT&CK rule name.
6. Only the four core detection scenarios were validated in detail.
7. No automated Sysmon configuration deployment was implemented.
8. Validation was performed in an isolated educational environment rather than production.

These limitations define the current maturity level of the lab and do not invalidate the successful telemetry tests.

---

## 9. Recommended Improvements

Future Sysmon improvements:

- validate additional Event IDs such as 7, 8, 10, 11, 12, and 23;
- tune noisy event categories;
- document inclusion and exclusion rules;
- add file-hash validation;
- add parent-child process analysis;
- validate telemetry from additional Windows endpoints;
- version the Sysmon configuration;
- document configuration changes in the project changelog;
- compare event volume before and after tuning.

---

## 10. Final Status

| Validation Area | Status |
|---|---|
| Sysmon service running | PASS |
| Active configuration loaded | PASS |
| Process Creation telemetry | PASS |
| Network Connection telemetry | PASS |
| Registry Value Set telemetry | PASS |
| DNS Query telemetry | PASS |
| Required event fields present | PASS |
| Screenshot evidence collected | PASS |
| Detection readiness | PASS |

Final result:

```text
OVERALL SYSMON VALIDATION: PASS
```

The Security Home Lab successfully demonstrates a working endpoint telemetry layer:

```text
Activity
    |
    v
Sysmon Event
    |
    v
Required Fields
    |
    v
Evidence
    |
    v
Detection Readiness
```
