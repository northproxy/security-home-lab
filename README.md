# Security Home Lab — Detection Engineering Portfolio

## Overview

This project is an educational Security Home Lab created to gain practical experience in:

- Virtual machine deployment and management
- Windows security monitoring
- SIEM implementation
- Endpoint telemetry collection
- Detection engineering
- Threat hunting
- Incident response workflows

The project simulates a small enterprise Blue Team environment where multiple virtual machines generate security telemetry, forward events to a SIEM platform, and support detection development.

The main goal was to understand the complete security monitoring lifecycle:

```text
Virtual Infrastructure
        |
        v
Endpoint Deployment
        |
        v
Telemetry Collection
        |
        v
SIEM Analysis
        |
        v
Detection Engineering
        |
        v
Incident Investigation
        |
        v
Continuous Improvement
```

## Learning Objectives

During this project, practical experience was gained with:

### Virtualization and Infrastructure

- Creating and managing virtual machines
- Configuring isolated lab networks
- Working with VM snapshots
- Managing multiple operating systems
- Designing a reproducible security testing environment

Technologies:

- Oracle VirtualBox
- Windows 11 virtual machine
- Ubuntu Server virtual machine
- Kali Linux virtual machine

### Windows Security Monitoring

Experience gained with:

- Windows Event Logs
- Sysmon installation and configuration
- Process monitoring
- Registry monitoring
- Network activity monitoring
- DNS telemetry analysis

### SIEM Engineering

Practical experience with:

- Splunk Enterprise deployment
- Splunk Universal Forwarder configuration
- Log ingestion pipelines
- Index management
- SPL query development
- Alert creation
- Dashboard planning

### Detection Engineering

Skills developed:

- Translating security events into detections
- Creating SPL detection logic
- Mapping detections to MITRE ATT&CK
- Validating alerts
- Reducing false positives
- Documenting detection use cases

## Lab Architecture

```text
Windows 11 Endpoint
        |
        v
      Sysmon
        |
        v
Splunk Universal Forwarder
        |
        v
Splunk Enterprise
        |
        v
 index=windows
        |
        v
Detection Rules and Alerts
```

## Virtual Machines

| VM | Purpose | Main Components |
|---|---|---|
| Windows 11 Endpoint | Endpoint monitoring | Sysmon, Splunk Universal Forwarder |
| Ubuntu Server | SIEM platform | Splunk Enterprise |
| Kali Linux | Security testing | Network and validation tools |

## Virtualization Skills Practiced

### VM Deployment

- Installing operating systems in virtual environments
- Configuring VM resources
- Managing storage allocation
- Creating reproducible lab environments

### Network Configuration

Implemented:

- NAT networking
- Host-only networking
- Internal lab communication
- Static IP planning

Example:

```text
192.168.56.0/24

Splunk Server:    192.168.56.30
Windows Endpoint: 192.168.56.10
Kali Linux:       192.168.56.104
```

### Lab Management

- Creating snapshots before major changes
- Testing configurations safely
- Recovering from configuration issues
- Maintaining an isolated security environment

## Implemented Detection Use Cases

| Detection | Sysmon Event ID | MITRE ATT&CK | SPL Status | Sigma Status |
|---|---:|---|---|---|
| Whoami Execution | 1 | T1033 — System Owner/User Discovery | Validated | Validated |
| Registry Run Key Modification | 13 | T1547.001 — Registry Run Keys / Startup Folder | Validated | Validated |
| PowerShell DNS Query | 22 | T1071.004 — Application Layer Protocol: DNS | Validated | Validated |
| PowerShell Network Connection | 3 | T1071 — Application Layer Protocol | Validated | Validated |
| PowerShell Encoded Command | 1 | T1059.001 — Command and Scripting Interpreter: PowerShell | Validated | Validated |

All five detections are implemented and validated both as SPL searches with scheduled Splunk alerts, and as Sigma rules converted and confirmed against live Splunk data — see `sigma/README.md` for the validation method.

## Tools Used

### Virtualization

- Oracle VirtualBox

### Operating Systems

- Windows 11
- Ubuntu Server
- Kali Linux

### Security Tools

- Sysmon
- Splunk Enterprise
- Splunk Universal Forwarder

### Frameworks

- MITRE ATT&CK

## Skills Demonstrated

### Infrastructure

- Virtual machine deployment
- Network configuration
- Linux and Windows administration
- Security lab design

### Blue Team

- Endpoint monitoring
- SIEM operations
- Detection engineering
- Threat hunting
- Incident response
- Live validation of hunting logic against Sysmon telemetry
- Baseline analysis of benign versus controlled network activity

### Security Engineering

- MITRE ATT&CK mapping
- SPL development
- Security documentation
- Evidence collection

## Project Documentation

### Planning and Architecture

- [Project Plan](docs/01-plan.md)
- [Architecture](docs/02-architektur.md)
- [Setup Guide](docs/03-setup-guide.md)
- [Detailed Setup Guide](docs/03_2-setup-guide-detailed.md)

### Engineering and Operations

- [Lessons Learned](docs/04-lessons-learned.md)
- [Project Logbook](docs/05-logbuch.md)
- [MITRE ATT&CK Mapping](docs/06-mitre-attack-mapping.md)
- [Detection Use Cases](docs/07-detection-use-cases.md)
- [Incident Response Workflow](docs/08-incident-response-workflow.md)
- [Threat Hunting Queries](docs/09-threat-hunting-queries.md)
- [Security Dashboard Design](docs/10-security-dashboard-design.md)
- [Security Control Matrix](docs/11-security-control-matrix.md)
- [Project Evidence Index](docs/12-project-evidence-index.md)
- [GitHub Project Structure](docs/13-github-project-structure.md)

## Validation Reports

The project validation is separated into three layers:

- [Sysmon Telemetry Validation](reports/sysmon_validation-results.md)
- [Splunk Ingestion and Detection Validation](reports/splunk_validation-results.md)
- [Alert Validation](reports/alerts_validation-results.md)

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

## Evidence Screenshots

- [Architecture Evidence](screenshots/architecture/)
- [Installation Evidence](screenshots/installation/)
- [Sysmon Evidence](screenshots/sysmon/)
- [Splunk Evidence](screenshots/splunk/)
- [Alert Evidence](screenshots/alerts/)
- [Threat Hunting Evidence](screenshots/threat-hunting/)

## Project Status

Completed:

- Virtual infrastructure
- Windows endpoint
- Splunk server
- Sysmon integration
- Universal Forwarder
- Log collection
- Detection rules (SPL)
- Alert validation
- MITRE ATT&CK mapping
- Threat hunting documentation
- Live validation of key threat-hunting queries against Sysmon Event IDs 1, 3, and 13
- Security Overview dashboard query correction and live validation using `Event.System.EventID` after `spath`
- Incident response workflow
- Validation reports
- Screenshot evidence, including threat-hunting evidence
- Sigma rules for all five validated detections (converted and validated against live Splunk data — see `sigma/README.md`)
- Phase 2: T1059.001 PowerShell Encoded Command — validated end-to-end with Sysmon Event ID 1, Splunk detection, scheduled alert, evidence capture, and Sigma conversion/live parity validation

Planned, not yet complete:

- Additional Sigma rules beyond the five validated detections (see `sigma/windows/future-rules.md`)

## Threat Hunting and Dashboard Validation

The hunting layer and Security Overview dashboard were aligned with the lab's real Sysmon XML field model.

Validated on 2026-09-08:

- Suspicious PowerShell execution hunt — PASS
- PowerShell network hunt — PASS
- Registry persistence hunt — PASS
- Network connection baseline — PASS
- Security Overview detection-relevant activity query — PASS

The working pattern is to run `spath` first and then extract/filter on `Event.System.EventID` and Sysmon `EventData` values. The dashboard no longer relies on the unavailable top-level `EventCode` field.

Evidence is stored under `screenshots/threat-hunting/`.

## Future Improvements

### Detection Expansion

- Additional MITRE ATT&CK techniques
- More Windows attack simulations
- Further Sigma rule development

### SOC Improvements

- Threat intelligence integration
- Automated enrichment
- SOAR workflow simulation

### Infrastructure Improvements

- Additional endpoints
- Active Directory integration
- Enterprise-like network segmentation

## Project Goal

This project represents a practical learning journey through:

```text
Virtualization
        +
System Administration
        +
Security Monitoring
        +
SIEM Engineering
        +
Detection Development
        +
Threat Hunting
        +
Incident Response
```

The final result is a reproducible Blue Team Security Lab demonstrating practical cybersecurity skills.