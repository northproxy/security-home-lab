# PROJECT.md

# Security Home Lab — Project Context Document

## Project Name

Security Home Lab — Blue Team Detection Engineering Portfolio

## 1. Project Overview

This project is a Windows Security Home Lab designed to demonstrate practical Blue Team, SOC Analyst, and Detection Engineering skills.

The project simulates a small enterprise security monitoring environment where endpoint telemetry is collected, forwarded to a SIEM platform, analyzed through detection rules, mapped to MITRE ATT&CK techniques, investigated through SOC workflows, and documented.

```text
Endpoint Activity
        |
        v
Telemetry Collection
        |
        v
SIEM Ingestion
        |
        v
Detection Engineering
        |
        v
Alert Generation
        |
        v
Investigation
        |
        v
Threat Hunting
        |
        v
Continuous Improvement
```

## 2. Main Project Goal

The goal is to build a reproducible security monitoring environment demonstrating:

- Endpoint visibility
- Windows security monitoring
- Sysmon telemetry analysis
- Splunk SIEM operations
- Detection rule creation
- MITRE ATT&CK mapping
- Threat hunting methodology
- Incident response documentation
- Virtual machine deployment and management

The final result should represent a professional Detection Engineer portfolio project.

## 3. Current Project Status

Status:

```text
CORE SPL DETECTIONS COMPLETE — SIGMA COVERAGE COMPLETE
```

Completed:

- [x] Virtual lab infrastructure
- [x] Windows 11 endpoint
- [x] Splunk Enterprise server
- [x] Sysmon installation and configuration
- [x] Splunk Universal Forwarder
- [x] Windows Event Collection
- [x] Sysmon telemetry collection
- [x] Detection development (SPL)
- [x] SPL queries
- [x] Alert validation
- [x] MITRE ATT&CK mapping
- [x] Threat hunting documentation
- [x] Incident response workflow
- [x] Security dashboard design
- [x] Evidence documentation
- [x] Sysmon validation report
- [x] Splunk validation report
- [x] Alert validation report
- [x] Sigma rules for the five validated detections — converted with sigma-cli/pySigma and validated against live Splunk data (see `sigma/README.md`)

Not yet done (tracked honestly, not marked complete until true):

- [ ] Sysmon field-extraction add-on — this lab currently extracts fields at search-time via `spath`/`eval` in every query (see `splunk/props.conf`); installing a proper add-on (e.g. Splunk Add-on for Sysmon) would remove that per-query overhead
- [ ] Additional Sigma rules beyond the five validated detections (see `sigma/windows/future-rules.md`)

Future development (beyond current scope):

- Additional detections (e.g. T1059.003 Windows Command Shell, scheduled tasks, LSASS access)
- More MITRE ATT&CK coverage
- Automated enrichment
- SOAR simulation
- Advanced dashboards
- Additional endpoints
- Active Directory integration
- Broader Sysmon config (file creation, image load, noise-reduction exclusions) — current config is intentionally narrow (3 process names) and should be documented as a known limitation, not the final state

### Next Development Phase

The next phase focuses on repository consistency and technical cleanup, followed by additional detection development beyond the five validated use cases.

#### Repository Cleanup and Consistency

- [x] Normalize repository line endings and add `.gitattributes` so Markdown, YAML, XML, and Splunk configuration files use consistent LF endings.
- [ ] Fix outdated or contradictory status statements across documentation, especially Sigma backlog and validation references.
- [ ] Verify all Markdown links and evidence references remain valid in the published repository.
- [ ] Replace placeholder content in `detections/windows/*.md` with complete detection documentation following Section 10.
- [ ] Replace the current placeholder `LICENSE` content with the full MIT License text.
- [ ] Keep screenshot evidence in `screenshots/` and continue validating referenced paths before publishing changes.

#### Detection and Hunting Consistency

- [x] Update threat-hunting queries to use the same explicit Sysmon XML field extraction model as the validated SPL detections.
- [x] Remove assumptions that fields such as `Image`, `CommandLine`, `TargetObject`, `DestinationIp`, and `DestinationPort` exist as top-level searchable fields when they are only available through search-time extraction.
- [x] Review dashboard queries and replace unavailable top-level fields such as `EventCode` with the actual Sysmon XML field structure or explicit extraction logic.
- [x] Keep detection, hunting, dashboard, and Sigma documentation aligned with the field-extraction model documented in `splunk/props.conf` for the currently implemented hunting and dashboard content.

Validation completed on 2026-09-08:

- Threat-hunting XML extraction validated against live Sysmon Event IDs 1, 3, 13, and 22.
- Live hunts validated for suspicious PowerShell execution, PowerShell network activity, registry persistence, and the network connection baseline.
- The Security Overview dashboard was corrected to use `Event.System.EventID` after `spath` instead of the unavailable top-level `EventCode` field.
- The revised dashboard query returned live 24-hour counts for all four core Sysmon Event IDs: 1, 3, 13, and 22.

#### Phase 2 — T1059.001 PowerShell Encoded Command

Current status:

```text
COMPLETE — VALIDATED END-TO-END
```

Planned validation workflow:

- [x] Generate controlled encoded PowerShell activity.
- [x] Confirm Sysmon Process Creation telemetry (Event ID 1).
- [x] Confirm the event is ingested into `index=windows`.
- [x] Validate the SPL detection against live data.
- [x] Review false positives and tune the query if necessary.
- [x] Configure a scheduled Splunk alert.
- [x] Confirm the alert appears in Trigger History / Triggered Alerts.
- [x] Capture Sysmon, Splunk, and alert evidence.
- [x] Validate the Sigma rule conversion with sigma-cli/pySigma.
- [x] Confirm the converted Sigma query detects the same live event.
- [x] Add or update the corresponding validation documentation.
- [x] Promote `sigma/windows/powershell-encoded-command.yml` from `experimental` to `stable` only after successful live validation.
- [x] Update `README.md`, `PROJECT.md`, and `CHANGELOG.md` only after the implementation status is accurate.

This phase should preserve the existing rule that evidence and validation must precede any claim that a detection is complete.

## 4. Lab Architecture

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
Detection Rules
        |
        v
Alerts
```

## 5. Infrastructure Components

### Windows Endpoint

Purpose:

- Generate controlled security activity
- Provide endpoint telemetry
- Support validation scenarios

Components:

- Windows 11
- Sysmon
- Splunk Universal Forwarder

### Splunk Enterprise Server

Purpose:

- Central log ingestion
- SPL search and analysis
- Scheduled detection alerts
- Dashboard visualization

Index:

```text
windows
```

### Sysmon

Purpose:

Provide endpoint telemetry for the five implemented detections.

Current scope (intentionally narrow — see Section 3):

| Event ID | Description | Currently Filtered To |
|---:|---|---|
| 1 | Process Creation | powershell.exe, cmd.exe, whoami.exe |
| 3 | Network Connection | powershell.exe |
| 13 | Registry Modification | \CurrentVersion\Run keys |
| 22 | DNS Query | powershell.exe |

Not yet enabled: file creation (11), image/DLL load, process access (e.g. LSASS), broader process coverage.

### Kali Linux

Purpose:

- Network validation
- Controlled security simulations
- Isolated testing

### Virtualization

Platform:

- Oracle VirtualBox

Practiced skills:

- VM creation and resource allocation
- NAT and host-only networking
- Static IP planning
- Snapshot management
- Multi-OS lab administration
- Safe rollback and recovery

## 6. Implemented Detection Use Cases

| Detection | Objective | Sysmon Event ID | MITRE ATT&CK | Severity | Sigma Rule |
|---|---|---:|---|---|---|
| Whoami Execution | Detect user discovery activity | 1 | T1033 | Low | Validated |
| Registry Run Key Modification | Detect persistence through Run Keys | 13 | T1547.001 | Medium | Validated |
| PowerShell DNS Query | Detect PowerShell-generated DNS activity | 22 | T1071.004 | Medium | Validated |
| PowerShell Network Connection | Detect PowerShell outbound communication | 3 | T1071 | Medium | Validated |
| PowerShell Encoded Command | Detect encoded PowerShell execution | 1 | T1059.001 | Medium | Validated |

All five are validated end-to-end at the SPL layer (see `reports/`), and the Sigma equivalents in `sigma/windows/*.yml` have been converted with sigma-cli/pySigma and confirmed against live Splunk data — see `sigma/README.md` for the validation method. Any future Sigma rules beyond these five must go through the same conversion-and-validation process before being described as complete.

## 7. Detection Engineering Workflow

Every detection follows this process:

```text
1. Generate controlled activity
2. Confirm Sysmon telemetry
3. Confirm Windows Event Log entry
4. Confirm Splunk ingestion
5. Build and validate SPL query
6. Configure scheduled alert
7. Map to MITRE ATT&CK
8. Capture evidence
9. Document results
10. Improve tuning
11. Port to Sigma and validate conversion (completed for all five validated detections; repeat for any new detection)
```

## 8. Repository Structure

```text
SECURITY-HOME-LAB
├── README.md
├── PROJECT.md
├── CHANGELOG.md
├── SECURITY.md
├── LICENSE
├── .gitignore
├── docs/
├── detections/
│   ├── spl/
│   └── windows/
├── reports/
├── screenshots/
│   ├── alerts/
│   ├── architecture/
│   ├── installation/
│   ├── splunk/
│   ├── sysmon/
│   └── threat-hunting/
├── sigma/
├── splunk/
├── sysmon/
└── threat-hunting/
```

## 9. Documentation Rules

When creating or modifying documentation:

Use:

- Markdown format
- Clear headings
- Tables where useful
- Code blocks for commands and queries
- Professional SOC terminology
- Evidence references
- Explicit validation steps

Avoid:

- Casual or vague language
- Unexplained abbreviations
- Unsupported claims
- Missing cleanup steps
- Missing evidence links
- Duplicated documentation without a clear purpose
- **Marking anything "Completed" that has not been implemented and validated** — a status claim in README/PROJECT.md/CHANGELOG must match the actual file content, not the intended end state

## 10. Detection Documentation Standard

Every new detection should include:

```text
Detection Name
Objective
Attack Scenario
Data Source
Telemetry Source
Detection Logic
SPL Query
MITRE ATT&CK Mapping
Severity
False Positives
Validation Steps
Investigation Guidance
Evidence
Cleanup
```

## 11. Security Documentation Philosophy

The project follows this detection-engineering lifecycle:

```text
Telemetry
    |
    v
Detection
    |
    v
Alert
    |
    v
Investigation
    |
    v
Response
    |
    v
Improvement
```

Documentation is part of the engineering process.

Every technical implementation should include:

- Explanation
- Validation
- Evidence
- Limitations
- Possible improvements

## 12. MITRE ATT&CK Coverage

Current techniques:

| Technique | Name | Tactic |
|---|---|---|
| T1033 | System Owner/User Discovery | Discovery |
| T1547.001 | Registry Run Keys / Startup Folder | Persistence |
| T1071 | Application Layer Protocol | Command and Control |
| T1071.004 | Application Layer Protocol: DNS | Command and Control |
| T1059.001 | Command and Scripting Interpreter: PowerShell | Execution |

Future additions may include:

- T1059.003 — Windows Command Shell
- Scheduled Tasks
- Services
- PowerShell Obfuscation
- Process Injection
- LSASS Access Monitoring

## 13. Threat Hunting Capability

Current hunts are documented in `docs/09-threat-hunting-queries.md`, with a copy/paste quick-reference in `threat-hunting/hunt-queries.md`.

Implemented hunts include:

- Suspicious PowerShell execution
- PowerShell network activity
- DNS activity
- Registry persistence
- Process creation timeline
- Rare process hunting
- Network connection baseline

Planned:

- File creation hunting (Sysmon Event ID 11 is not yet enabled)

The hunting layer now uses the same explicit Sysmon XML search-time extraction model as the validated SPL detections. The extraction pattern has been verified against live Sysmon Event IDs 1, 3, 13, and 22.

Live validation completed on 2026-09-08:

| Hunt | Sysmon Event ID | Result | Evidence |
|---|---:|---|---|
| Suspicious PowerShell Execution | 1 | PASS | `screenshots/threat-hunting/powershell-execution-hunt.png` |
| PowerShell Network Hunting | 3 | PASS | `screenshots/threat-hunting/powershell-network-hunt.png` |
| Registry Persistence Hunting | 13 | PASS | `screenshots/threat-hunting/registry-persistence-hunt.png` |
| Network Connection Baseline | 3 | PASS | `screenshots/threat-hunting/network-connection-baseline.png` |

The registry persistence hunt intentionally uses `CurrentVersion\\Run*`, so it also matches `RunOnce` paths. The network baseline may include benign background traffic such as OneDrive and should be interpreted as baseline context rather than suspicious activity by itself.

```text
Hypothesis
    |
    v
SPL Query
    |
    v
Analysis
    |
    v
Validation
    |
    v
Detection Improvement
```

## 14. Incident Response Workflow

```text
Alert
    |
    v
Triage
    |
    v
Investigation
    |
    v
Evidence Collection
    |
    v
Containment Decision
    |
    v
Documentation
    |
    v
Improvement
```

## 15. Evidence and Validation Requirements

Evidence should include:

### Sysmon

- Service status
- Active configuration
- Event screenshots
- Required event fields

### Splunk

- Index ingestion
- Data-source overview
- SPL detection results
- Extracted fields

### Alerts

- Alert name
- Enabled state
- Schedule
- Trigger condition
- Trigger History or Triggered Alerts entry

### Validation Reports

The repository contains three validation layers:

- `reports/sysmon_validation-results.md`
- `reports/splunk_validation-results.md`
- `reports/alerts_validation-results.md`

These reports replace the old generic `reports/validation-results.md`.

Evidence screenshots referenced by these reports must be present in `screenshots/` in any published copy of the repository — a report that cites a screenshot path which does not exist undermines the validation claim.

## 16. Claude Working Instructions

When modifying this project:

1. Preserve the existing architecture and naming conventions.
2. Keep documentation professional and evidence-based.
3. Add validation steps for technical changes.
4. Reference MITRE ATT&CK where applicable.
5. Prefer practical SOC and Detection Engineering examples.
6. Avoid unnecessary complexity.
7. Do not recreate `reports/validation-results.md`.
8. Use the three current validation reports according to their scope.
9. Keep private or environment-specific material out of public folders.
10. Update `CHANGELOG.md` after meaningful project changes.
11. Never mark a feature "Completed" in README.md, PROJECT.md, or CHANGELOG.md unless the corresponding file actually contains working, validated content — check the file, not just the intent, before updating status.
12. Do not leave tracked files empty; either populate them or remove them from the repository structure.

Use the following folders according to purpose:

```text
docs/
detections/
reports/
screenshots/
sigma/
splunk/
sysmon/
threat-hunting/
```

## 17. Project Identity

This project represents:

```text
Virtualization
        +
Security Engineering
        +
SIEM Operations
        +
Detection Development
        +
Threat Hunting
        +
Incident Response
        +
Documentation
```

The final objective is a complete Blue Team Detection Engineering portfolio demonstrating practical cybersecurity skills — with status claims that are always accurate to the current state of the repository.