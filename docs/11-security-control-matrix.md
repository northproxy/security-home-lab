# 11 -- Security Control Matrix

# Security Home Lab Control Coverage Matrix

## Overview

This document maps implemented security controls to:

-   Data sources
-   Detection capabilities
-   MITRE ATT&CK techniques
-   Evidence collected
-   Current implementation status

The purpose is to demonstrate security monitoring coverage and provide a
structured overview of the lab capabilities.

------------------------------------------------------------------------

# Control Matrix

  ----------------------------------------------------------------------------------
  Control       Data Source Detection      MITRE       Evidence        Status
  ------------- ----------- -------------- ----------- --------------- -------------
  Endpoint      Sysmon      Process        T1033       Splunk Events   Implemented
  Process       Event ID 1  Creation                                   
  Monitoring                Detection                                  

  Registry      Sysmon      Run Key        T1547.001   Alert           Implemented
  Persistence   Event ID 13 Modification               Validation      
  Monitoring                Detection                                  

  DNS Activity  Sysmon      PowerShell DNS T1071.004   Splunk Search   Implemented
  Monitoring    Event ID 22 Detection                                  

  Network       Sysmon      PowerShell     T1071       Splunk Alert    Implemented
  Connection    Event ID 3  Network                                    
  Monitoring                Detection                                  

  File Creation Sysmon      File Creation  \-          Sysmon Events   Implemented
  Monitoring    Event ID 11 Hunt                                       

  Windows Event Windows     Log Forwarding \-          index=windows   Implemented
  Collection    Event Logs                                             
  ----------------------------------------------------------------------------------

------------------------------------------------------------------------

# Security Monitoring Controls

## Control 1: Endpoint Visibility

### Objective

Provide visibility into endpoint execution activity.

### Implementation

Components:

-   Windows 11
-   Sysmon
-   Splunk Universal Forwarder
-   Splunk Enterprise

### Evidence

Collected:

-   Process creation events
-   Parent process information
-   Command lines

Status:

✅ Complete

------------------------------------------------------------------------

# Control 2: Persistence Detection

## Objective

Identify attempts to maintain access after reboot.

### Detection

Registry Run Key Monitoring

Source:

    Sysmon Event ID 13

MITRE:

    T1547.001

Evidence:

-   TargetObject
-   Modified value
-   Responsible process

Status:

✅ Complete

------------------------------------------------------------------------

# Control 3: Command and Control Visibility

## Objective

Detect suspicious communication patterns.

## DNS Monitoring

Source:

    Sysmon Event ID 22

MITRE:

    T1071.004

Evidence:

-   QueryName
-   QueryResults
-   Process

Status:

✅ Complete

------------------------------------------------------------------------

## Network Monitoring

Source:

    Sysmon Event ID 3

MITRE:

    T1071

Evidence:

-   Destination IP
-   Port
-   Protocol
-   Process

Status:

✅ Complete

------------------------------------------------------------------------

# Control 4: Detection Engineering

## Objective

Convert telemetry into actionable detections.

Implemented:

-   SPL queries
-   Saved searches
-   Scheduled alerts
-   Detection documentation

Evidence:

    detections/
    docs/
    screenshots/

Status:

✅ Complete

------------------------------------------------------------------------

# Control 5: Incident Response Readiness

## Objective

Provide a documented response workflow.

Implemented:

-   Alert triage
-   Investigation process
-   Evidence collection
-   Lessons learned

Evidence:

    08-incident-response-workflow.md

Status:

✅ Complete

------------------------------------------------------------------------

# Control 6: Threat Hunting Capability

## Objective

Perform proactive investigation beyond alerts.

Implemented hunts:

-   Suspicious PowerShell
-   DNS activity
-   Network connections
-   Registry persistence
-   Rare processes

Evidence:

    09-threat-hunting-queries.md

Status:

✅ Complete

------------------------------------------------------------------------

# MITRE ATT&CK Coverage

Current techniques:

  Technique   Name                          Tactic
  ----------- ----------------------------- ---------------------
  T1033       System Owner/User Discovery   Discovery
  T1547.001   Registry Run Keys             Persistence
  T1071       Application Layer Protocol    Command and Control
  T1071.004   DNS                           Command and Control

------------------------------------------------------------------------

# Evidence Collection

Collected evidence:

## Logs

-   Windows Event Logs
-   Sysmon Operational Logs

## Splunk

-   Search results
-   Detection alerts
-   Reports

## Documentation

-   Architecture
-   Setup guides
-   Use cases
-   Incident workflow

------------------------------------------------------------------------

# Security Maturity Level

Current state:

  Capability              Level
  ----------------------- ----------
  Telemetry Collection    Complete
  SIEM Integration        Complete
  Detection Engineering   Complete
  Alerting                Complete
  MITRE Mapping           Complete
  Threat Hunting          Basic
  Automation              Future

------------------------------------------------------------------------

# Future Security Controls

Planned additions:

## Identity Monitoring

-   Failed login detection
-   Privileged account monitoring

## Persistence

-   Scheduled Tasks
-   Services
-   Startup Folder

## Defense Evasion

-   PowerShell obfuscation
-   Process injection

## Automation

-   SOAR workflows
-   Automated enrichment
-   Case management

------------------------------------------------------------------------

# Conclusion

The Security Home Lab demonstrates a complete security monitoring
lifecycle:

    Telemetry
        ↓
    Detection
        ↓
    Alert
        ↓
    Investigation
        ↓
    Response
        ↓
    Improvement

The project provides documented evidence of practical Blue Team and
Detection Engineering skills.
