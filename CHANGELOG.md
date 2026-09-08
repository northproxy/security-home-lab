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

Phase 2 — completed 2026-09-08

T1059.001 PowerShell Encoded Command Execution

Added

SPL detection for PowerShell encoded command execution

Sigma rule: sigma/windows/powershell-encoded-command.yml

Scheduled Splunk alert: PowerShell Encoded Command Execution

Evidence for Sysmon Event ID 1, Splunk detection, and Triggered Alerts

Validated

Controlled PowerShell -EncodedCommand activity generated successfully

Sysmon Process Creation Event ID 1 confirmed locally

Event ingestion confirmed in index=windows

SPL detection confirmed against live Sysmon telemetry

Seven-day false-positive review completed; only controlled lab executions were observed

Scheduled Splunk alert configured and triggered successfully

Triggered Alerts / Trigger History confirmed

Sigma rule passed sigma check with 0 errors, 0 condition errors, and 0 validation issues

Sigma rule converted successfully with:

sigma-cli 3.1.0

pySigma

Splunk backend

splunk_windows processing pipeline

Converted Sigma detection logic matched the same live PowerShell -EncodedCommand event in Splunk

Changed

sigma/windows/powershell-encoded-command.yml promoted from experimental to stable

Phase 2 status updated from IN PROGRESS — NOT YET VALIDATED END-TO-END to COMPLETE — VALIDATED END-TO-END

Evidence

screenshots/sysmon/powershell-encoded-command-event-id-1.png

screenshots/splunk/powershell-encoded-command-detection.png

screenshots/alerts/powershell-encoded-command-triggered-alert.png

Repository consistency and threat-hunting validation update — 2026-09-08

Changed

Normalized repository text handling with .gitattributes and removed the temporary full-tree.txt file from tracking

Updated docs/09-threat-hunting-queries.md and threat-hunting/hunt-queries.md to use the validated Sysmon XML search-time extraction pattern

Replaced assumptions about top-level Image, CommandLine, DestinationIp, DestinationPort, QueryName, TargetObject, and related fields with explicit spath + mvfind/mvindex extraction

Updated splunk/dashboards/security-overview.md to replace EventCode with Event.System.EventID after spath

Renamed the dashboard proxy panel from "Triggered Alerts (24h)" to "Detection-Relevant Activity (24h)" so the label matches what the query actually measures

Validated

Suspicious PowerShell Execution hunt — PASS

PowerShell Network Hunting — PASS

Registry Persistence Hunting — PASS

Network Connection Baseline — PASS

Security Overview detection-relevant activity query — PASS

Live 24-hour dashboard counts observed during validation:

Event ID 1: 832
Event ID 3: 20
Event ID 13: 371
Event ID 22: 37

Evidence

Added threat-hunting screenshots for PowerShell execution, PowerShell network activity, registry persistence, and network connection baseline

Documentation

Updated PROJECT.md to mark hunting and dashboard field-extraction consistency work complete

README.md updated to reflect live threat-hunting validation, dashboard validation, threat-hunting evidence, and the current Phase 2 status

