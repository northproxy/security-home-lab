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

Sigma rule file stubs for the four core detections (structure and naming only — logic not yet implemented, see sigma/README.md)

Changed

Reorganized detections into detections/windows/ and detections/spl/

Separated validation into three layers:

reports/sysmon_validation-results.md

reports/splunk_validation-results.md

reports/alerts_validation-results.md

Replaced the old generic reports/validation-results.md

Updated README with virtualization experience, documentation links, evidence, and validation reports

Updated the project evidence index with current screenshot and report paths

Validation Status

Sysmon Telemetry Validation                 PASS
Splunk Ingestion and Detection Validation  PASS
Scheduled Alert Validation                 PASS

Sigma rule implementation                  PLANNED, NOT YET VALIDATED
