Changelog

All notable changes to the Security Home Lab project are documented in this file.

v1.0

Initial public-ready Security Home Lab release.

Added

VirtualBox-based security lab infrastructure

Windows 11 monitored endpoint

Ubuntu-based Splunk Enterprise server

Kali Linux testing environment

NAT and host-only network configuration

Sysmon installation and configuration

Splunk Universal Forwarder configuration

Windows and Sysmon log ingestion into index=windows

Four validated detection use cases (SPL):

Whoami Execution

Registry Run Key Modification

PowerShell DNS Query

PowerShell Network Connection

MITRE ATT&CK mapping

SPL detection queries

Scheduled Splunk alerts

Threat hunting queries

Incident response workflow

Security dashboard design

Security control matrix

Project evidence index

Sysmon configuration and deployment documentation

Splunk configuration documentation

Architecture, installation, Sysmon, Splunk, and alert screenshots

Sysmon telemetry validation report

Splunk ingestion and detection validation report

Alert validation report

SECURITY.md

PROJECT.md

Public repository structure and .gitignore

Sigma rule file stubs for the four core detections (structure and naming only at v1.0 — see v1.1 below for implementation)

Changed

Reorganized detections into detections/windows/ and detections/spl/

Separated validation into three layers:

reports/sysmon_validation-results.md

reports/splunk_validation-results.md

reports/alerts_validation-results.md

Replaced the old generic reports/validation-results.md

Updated README with virtualization experience, documentation links, evidence, and validation reports

Updated the project evidence index with current screenshot and report paths

v1.1

Sigma rule implementation and detection query corrections.

Added

Sigma rule logic for all four core detections:

whoami-execution.yml (T1033)

registry-run-key.yml (T1547.001)

powershell-dns.yml (T1071.004)

powershell-network.yml (T1071)

Each converted with sigma-cli / pysigma-backend-splunk and validated against live Splunk data

sigma/windows/future-rules.md — backlog of Sigma rules planned beyond the four core detections

SECURITY.md, LICENSE, splunk/README.md, splunk/dashboards/security-overview.md, sysmon/event-id-reference.md, threat-hunting/hunt-queries.md — previously empty tracked files, now populated

Changed

detections/spl/queries.md: replaced simplified (non-functional) SPL queries with the actual working spath/eval-based queries validated against this lab's raw Sysmon XML

splunk/props.conf and splunk/transforms.conf: corrected to accurately describe that no Sysmon field-extraction add-on is installed, replacing an earlier draft that assumed a working REPORT-based extraction

splunk/saved-searches.md: updated the four scheduled alert searches to the corrected, working query form

sigma/README.md: updated from "planned" to implemented-and-validated, with the validation method documented

README.md, PROJECT.md: Sigma status updated from "Planned" to "Validated" across all status tables

Fixed

Documentation previously described Sigma rules and certain Splunk field extractions as functioning when they were not; all affected status claims now match validated, working content

Validation Status

Sysmon Telemetry Validation                 PASS
Splunk Ingestion and Detection Validation  PASS
Scheduled Alert Validation                 PASS
Sigma Rule Conversion and Validation       PASS

Phase 2 (in progress)

Started 2026-08-09: T1059.001 PowerShell Encoded Command Execution

Draft SPL query added (detections/spl/queries.md, Detection 5) — not yet run against live data

Draft Sigma rule added (sigma/windows/powershell-encoded-command.yml, status: experimental) — conversion confirmed with sigma-cli/pySigma, matches the hand-written SPL query logic exactly

No Sysmon config change required for this detection (powershell.exe already covered under Event ID 1)

Not yet done: live telemetry confirmation, Splunk ingestion confirmation, scheduled alert, alert validation evidence — see detections/spl/queries.md Detection 5 for the remaining validation steps