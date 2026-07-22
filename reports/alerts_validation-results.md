# Alert Validation Results

## Project

Security Home Lab — Windows Detection Engineering with Sysmon and Splunk

## Validation Objective

This report documents the final alert-validation stage of the Security Home Lab.

The purpose of this validation was to confirm that previously validated SPL detection searches were configured as scheduled alerts and that controlled test activity produced visible entries in Splunk Triggered Alerts.

```text
Controlled Test Activity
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
Scheduled Alert
        |
        v
Triggered Alert
```

The following alert use cases were validated:

1. Whoami Execution
2. Registry Run Key Modification
3. PowerShell DNS Query
4. PowerShell Network Connection

---

## 1. Validation Environment

| Component | Role |
|---|---|
| Windows 11 Endpoint | Generates controlled endpoint activity |
| Sysmon | Produces endpoint telemetry |
| Splunk Universal Forwarder | Sends Windows and Sysmon events |
| Splunk Enterprise | Executes detection searches and scheduled alerts |
| Splunk Index | `windows` |
| Oracle VirtualBox | Provides the isolated virtual lab environment |

## Related Validation Reports

This report focuses only on the alerting layer.

Detailed telemetry and SPL validation are documented separately:

- [Sysmon Telemetry Validation](sysmon_validation-results.md)
- [Splunk Ingestion and Detection Validation](splunk_validation-results.md)

---

## 2. Alert Validation Method

Each alert validation followed the same process:

1. Confirm that the corresponding SPL detection search returned the expected event.
2. Confirm that the saved alert was enabled.
3. Review the alert schedule and trigger condition.
4. Generate one controlled test activity on the Windows endpoint.
5. Confirm the matching Sysmon event and Splunk detection result.
6. Review Splunk Triggered Alerts or Trigger History.
7. Capture a screenshot of the successful alert trigger.
8. Remove test artifacts where applicable.

---

## 3. Alert Configuration Summary

All four alerts were observed with the following common configuration:

| Setting | Observed Value |
|---|---|
| Status | Enabled |
| Type | Scheduled alert |
| Schedule | Hourly |
| Trigger condition | Number of Results > 0 |
| Action | Add to Triggered Alerts |

---

## 4. Validation Summary

| Alert | Test activity | Sysmon Event ID | MITRE ATT&CK | Alert result | Status |
|---|---|---:|---|---|---|
| Whoami Execution | `whoami` | 1 | T1033 | Trigger confirmed | PASS |
| Registry Run Key Modification | Controlled `SecurityLabTest` Run Key value | 13 | T1547.001 | Trigger confirmed | PASS |
| PowerShell DNS Query | `Resolve-DnsName example.com` | 22 | T1071.004 | Trigger confirmed | PASS |
| PowerShell Network Connection | `Invoke-WebRequest https://example.com` | 3 | T1071 | Trigger confirmed | PASS |

Overall result:

```text
4 of 4 scheduled alerts validated successfully
```

---

## 5. Alert 01 — Whoami Execution

### Objective

Confirm that execution of `whoami.exe` produces a scheduled Splunk alert.

### Test Activity

```powershell
whoami
```

### Detection Basis

```text
Sysmon Event ID 1 — Process Creation
```

Expected process:

```text
C:\Windows\System32\whoami.exe
```

### Alert

```text
Alert - Whoami Execution
```

### Observed Result

- The SPL search returned matching `whoami.exe` events.
- The alert was enabled.
- The alert used a scheduled execution model.
- The trigger condition was `Number of Results > 0`.
- The alert appeared in Triggered Alerts or Trigger History.

### MITRE ATT&CK

```text
T1033 — System Owner/User Discovery
Tactic: Discovery
```

### Evidence

- Detection result: `screenshots/splunk/whoami-detection-results.png`
- Alert trigger: `screenshots/alerts/whoami-alert-triggered.png`

### Result

```text
PASS
```

---

## 6. Alert 02 — Registry Run Key Modification

### Objective

Confirm that a controlled Registry Run Key modification produces a scheduled Splunk alert.

### Test Activity

A test value named `SecurityLabTest` was created under:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
```

Test value:

```text
notepad.exe
```

### Detection Basis

```text
Sysmon Event ID 13 — Registry Value Set
```

### Alert

```text
Alert - Registry Run Key Modification
```

### Observed Result

- The SPL search returned matching Event ID 13 records.
- The Run Key path and `SecurityLabTest` value were visible.
- The configured value `notepad.exe` was extracted.
- The alert was enabled and scheduled.
- The alert appeared in Triggered Alerts or Trigger History.

### MITRE ATT&CK

```text
T1547.001 — Registry Run Keys / Startup Folder
Tactic: Persistence
```

### Evidence

- Detection result: `screenshots/splunk/registry-run-key-detection-results.png`
- Alert trigger: `screenshots/alerts/registry-run-key-alert-triggered.png`

### Cleanup

The `SecurityLabTest` value was removed after validation.

### Result

```text
PASS
```

---

## 7. Alert 03 — PowerShell DNS Query

### Objective

Confirm that a DNS query initiated by PowerShell produces a scheduled Splunk alert.

### Test Activity

```powershell
Resolve-DnsName example.com
```

### Detection Basis

```text
Sysmon Event ID 22 — DNS Query
```

### Alert

```text
Alert - PowerShell DNS Query
```

### Observed Result

- The SPL search returned matching PowerShell DNS events.
- `example.com` was visible as the query name.
- Query results and process context were available.
- The alert was enabled and scheduled.
- The alert appeared in Triggered Alerts or Trigger History.

### MITRE ATT&CK

```text
T1071.004 — Application Layer Protocol: DNS
Tactic: Command and Control
```

### Evidence

- Detection result: `screenshots/splunk/powershell-dns-detection-results.png`
- Alert trigger: `screenshots/alerts/powershell-dns-alert-triggered.png`

### Result

```text
PASS
```

---

## 8. Alert 04 — PowerShell Network Connection

### Objective

Confirm that an outbound HTTPS connection initiated by PowerShell produces a scheduled Splunk alert.

### Test Activity

```powershell
Invoke-WebRequest https://example.com
```

### Detection Basis

```text
Sysmon Event ID 3 — Network Connection
```

### Alert

```text
Alert - PowerShell Network Connection
```

### Observed Result

- The SPL search returned outbound PowerShell network events.
- Destination IP addresses were extracted.
- Destination port `443` and protocol `tcp` were visible.
- The alert was enabled and scheduled.
- The alert appeared in Triggered Alerts or Trigger History.

### MITRE ATT&CK

```text
T1071 — Application Layer Protocol
Tactic: Command and Control
```

### Evidence

- Detection result: `screenshots/splunk/powershell-network-detection-results.png`
- Alert trigger: `screenshots/alerts/powershell-network-alert-triggered.png`

### Result

```text
PASS
```

---

## 9. Alert Time-Window Review

The validated detection searches used a broad search window:

```text
earliest=-24h
```

Because the alerts run hourly, the same event can remain inside the search window for multiple alert executions. This can produce repeated triggers for one underlying activity.

This behavior confirms that the alerts work, but it reduces one-to-one correlation between a specific test event and a specific alert execution.

### Recommended Hourly Window

```text
earliest=-65m@m latest=@m
```

Alternative:

```text
earliest=-1h latest=now
```

### Recommended Short Validation Window

```text
earliest=-5m@m latest=@m
```

A narrower search window will:

- reduce duplicate alerts;
- improve correlation between activity time and alert time;
- produce cleaner Trigger History evidence;
- simplify analyst triage.

---

## 10. Evidence Quality Review

The alert evidence demonstrates:

- alert name;
- enabled state;
- scheduled execution;
- trigger condition;
- alert action;
- successful Trigger History or Triggered Alerts entry.

The related Splunk screenshots demonstrate:

- the detection search;
- matching events;
- extracted fields;
- timestamps;
- host and process context.

Together, the evidence supports the following validation chain:

```text
Telemetry received
        +
Detection matched
        +
Alert triggered
```

---

## 11. Limitations

The following limitations apply to the current validation:

1. The alerts use a broad 24-hour search window, which can cause duplicate triggers.
2. Trigger History confirms execution, but a narrower time window would provide stronger one-to-one event correlation.
3. Laboratory hostnames, usernames, IP addresses, and timestamps are visible in some screenshots.
4. No automated enrichment, risk scoring, or SOAR response is implemented.
5. Validation was performed in an isolated educational lab rather than a production environment.
6. Alert tuning was limited to the implemented test scenarios.

These limitations define the current maturity level of the project and do not invalidate the successful alert tests.

---

## 12. Recommended Follow-Up Validation

For a cleaner final validation cycle:

1. Change each alert to a five-minute or one-hour search window.
2. Clear or note the previous Trigger History state.
3. Record the test start time.
4. Generate one controlled activity.
5. Confirm one matching Sysmon event.
6. Confirm one Splunk detection result.
7. Confirm one new alert trigger.
8. Capture the alert View Results page.
9. Record the alert execution time.
10. Remove test artifacts where applicable.

---

## 13. Final Conclusion

The Security Home Lab successfully validated the scheduled alerting layer for all four implemented detections.

Final result:

```text
Whoami Execution                     PASS
Registry Run Key Modification       PASS
PowerShell DNS Query                PASS
PowerShell Network Connection       PASS
```

Overall alert-validation status:

```text
PASS — All four scheduled alerts were validated successfully.
```
