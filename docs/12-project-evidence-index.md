# 12 — Project Evidence Index

# Security Home Lab Evidence Repository Index

## Overview

This document provides a traceable index of evidence collected during the Security Home Lab implementation.

The evidence chain is:

```text
Security Activity
        |
        v
Sysmon Event
        |
        v
Splunk Search
        |
        v
Detection
        |
        v
Alert
        |
        v
Validation Report
        |
        v
Documentation
```

## Evidence Structure

```text
SECURITY-HOME-LAB
├── detections/
├── docs/
├── reports/
├── screenshots/
│   ├── alerts/
│   ├── architecture/
│   ├── installation/
│   ├── splunk/
│   └── sysmon/
├── sigma/
├── splunk/
├── sysmon/
└── README.md
```

## Validation Reports

The project validation is separated into three reports:

- [Sysmon Telemetry Validation](../reports/sysmon_validation-results.md)
- [Splunk Ingestion and Detection Validation](../reports/splunk_validation-results.md)
- [Alert Validation](../reports/alerts_validation-results.md)

```text
Endpoint Activity
        |
        v
Sysmon Telemetry Validation
        |
        v
Splunk Ingestion and Detection Validation
        |
        v
Scheduled Alert Validation
```

The old generic file `reports/validation-results.md` is no longer used.

## Detection Evidence Matrix

| Detection | Test Activity | Sysmon Event | Splunk Evidence | Alert Evidence | MITRE ATT&CK |
|---|---|---:|---|---|---|
| Whoami Execution | `whoami` | 1 | `screenshots/splunk/whoami-detection-results.png` | `screenshots/alerts/whoami-alert-triggered.png` | T1033 |
| Registry Run Key Modification | Controlled `SecurityLabTest` value | 13 | `screenshots/splunk/registry-run-key-detection-results.png` | `screenshots/alerts/registry-run-key-alert-triggered.png` | T1547.001 |
| PowerShell DNS Query | `Resolve-DnsName example.com` | 22 | `screenshots/splunk/powershell-dns-detection-results.png` | `screenshots/alerts/powershell-dns-alert-triggered.png` | T1071.004 |
| PowerShell Network Connection | `Invoke-WebRequest https://example.com` | 3 | `screenshots/splunk/powershell-network-detection-results.png` | `screenshots/alerts/powershell-network-alert-triggered.png` | T1071 |

## Infrastructure Evidence

### Virtualization and Architecture

Evidence includes:

- VirtualBox VM inventory
- VM resource settings
- Network topology
- Windows, Ubuntu, and Kali lab systems

Files:

- `screenshots/architecture/lab-topology.png`
- `screenshots/architecture/VirtualBox_manager.jpg`
- `screenshots/installation/`

### Splunk Server

Evidence includes:

- Splunk Enterprise running
- Web interface access
- Receiver and index configuration
- Data ingestion

Related documentation:

- [Architecture](02-architektur.md)
- [Detailed Setup Guide](03_2-setup-guide-detailed.md)

### Windows Endpoint

Evidence includes:

- Windows 11 endpoint
- Sysmon service running
- Active Sysmon configuration
- Event generation

Related documentation:

- [Setup Guide](03-setup-guide.md)
- [Detailed Setup Guide](03_2-setup-guide-detailed.md)

## Sysmon Evidence

Validated screenshots:

| Evidence | File |
|---|---|
| Sysmon service running | `screenshots/sysmon/sysmon-service-running.jpg` |
| Active Sysmon configuration | `screenshots/sysmon/sysmon-config-active.jpg` |
| Event ID 1 — Process Creation | `screenshots/sysmon/event-id-1-whoami.jpg` |
| Event ID 3 — Network Connection | `screenshots/sysmon/event-id-3-powershell-network.jpg` |
| Event ID 13 — Registry Value Set | `screenshots/sysmon/event-id-13-registry-run-key.jpg` |
| Event ID 22 — DNS Query | `screenshots/sysmon/event-id-22-powershell-dns.jpg` |

See:

- [Sysmon Screenshot Index](../screenshots/sysmon/README.md)
- [Sysmon Validation Report](../reports/sysmon_validation-results.md)

## Splunk Evidence

### Index Validation

```spl
index=windows
```

### Validated Data Sources

- `WinEventLog:Security`
- `WinEventLog:Microsoft-Windows-Sysmon/Operational`
- `WinEventLog:System`
- `WinEventLog:Application`

### Evidence Files

| Validation Area | File |
|---|---|
| Windows index overview | `screenshots/splunk/01-index-windows-overview.png` |
| Sysmon event distribution | `screenshots/splunk/02-sysmon-event-distribution.png` |
| Whoami search | `screenshots/splunk/whoami-detection-results.png` |
| Registry Run Key search | `screenshots/splunk/registry-run-key-detection-results.png` |
| PowerShell DNS search | `screenshots/splunk/powershell-dns-detection-results.png` |
| PowerShell network search | `screenshots/splunk/powershell-network-detection-results.png` |
| Data-source overview | `screenshots/splunk/07-data-sources-overview.png` |

See:

- [Splunk Screenshot Index](../screenshots/splunk/README.md)
- [Splunk Validation Report](../reports/splunk_validation-results.md)

## Alert Evidence

Configured and validated alerts:

| Alert | Status | Screenshot |
|---|---|---|
| Whoami Execution | PASS | `screenshots/alerts/whoami-alert-triggered.png` |
| Registry Run Key Modification | PASS | `screenshots/alerts/registry-run-key-alert-triggered.png` |
| PowerShell DNS Query | PASS | `screenshots/alerts/powershell-dns-alert-triggered.png` |
| PowerShell Network Connection | PASS | `screenshots/alerts/powershell-network-alert-triggered.png` |

Common observed configuration:

- Scheduled execution
- Hourly schedule
- Trigger condition: Number of Results > 0
- Action: Add to Triggered Alerts

See:

- [Alert Screenshot Index](../screenshots/alerts/README.md)
- [Alert Validation Report](../reports/alerts_validation-results.md)

## Detection Documentation

| Detection | Documentation |
|---|---|
| Whoami Execution | `detections/windows/whoami-execution.md` |
| Registry Run Key Modification | `detections/windows/registry-run-key.md` |
| PowerShell DNS Query | `detections/windows/powershell-dns.md` |
| PowerShell Network Connection | `detections/windows/powershell-network.md` |

SPL queries:

- `detections/spl/queries.md`

Sigma rules:

- `sigma/windows/whoami-execution.yml`
- `sigma/windows/registry-run-key.yml`
- `sigma/windows/powershell-dns.yml`
- `sigma/windows/powershell-network.yml`

## Validation Checklist

### Infrastructure

- [x] Windows endpoint operational
- [x] Splunk server operational
- [x] Universal Forwarder connected
- [x] Sysmon installed
- [x] Virtual lab evidence captured

### Telemetry

- [x] Process events collected
- [x] Network events collected
- [x] Registry events collected
- [x] DNS events collected
- [x] Required event fields validated

### Splunk

- [x] `index=windows` available
- [x] Configured Windows sources received
- [x] SPL searches validated
- [x] Detection fields extracted

### Alerts

- [x] Four alerts enabled
- [x] Trigger conditions reviewed
- [x] Trigger History captured
- [x] End-to-end alert validation completed

### Documentation

- [x] Sysmon validation report
- [x] Splunk validation report
- [x] Alert validation report
- [x] Detection documentation
- [x] MITRE ATT&CK mapping
- [x] Screenshot indexes

## Project Traceability

Each implemented detection can be traced through:

```text
Detection Documentation
        |
        +-- Sysmon Event
        |
        +-- SPL Query
        |
        +-- Splunk Result
        |
        +-- Scheduled Alert
        |
        +-- MITRE ATT&CK Technique
        |
        +-- Screenshot Evidence
        |
        +-- Validation Report
```

## Final Project Status

Completed:

- [x] Lab infrastructure
- [x] Endpoint monitoring
- [x] SIEM integration
- [x] Detection engineering
- [x] MITRE ATT&CK mapping
- [x] SOC documentation
- [x] Incident workflow
- [x] Threat hunting
- [x] Dashboard design
- [x] Evidence documentation
- [x] Layered validation reporting

The Security Home Lab contains a complete, documented, and traceable detection engineering lifecycle.
