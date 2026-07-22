# 10 -- Security Dashboard Design

# Splunk Security Monitoring Dashboard

## Overview

This document describes the design of Splunk dashboards for the Security
Home Lab.

The goal is to provide visibility into:

-   Endpoint activity
-   Sysmon telemetry
-   Detection events
-   Network activity
-   Threat hunting results

Dashboard workflow:

    Data Collection
          |
          |
    Splunk Index: windows
          |
          |
    Dashboard Panels
          |
          |
    Security Monitoring

------------------------------------------------------------------------

# Dashboard 1: Executive Security Overview

## Purpose

Provide a high-level view of endpoint security status.

## Panels

### Total Events

Query:

``` spl
index=windows
| stats count
```

Displays:

-   Total collected events
-   Current telemetry volume

------------------------------------------------------------------------

### Sysmon Events Overview

Query:

``` spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| stats count by "Event.System.EventID"
```

Displays:

-   Event ID distribution
-   Activity trends

------------------------------------------------------------------------

### Detection Alerts

Query:

``` spl
index=_alerts
| stats count by alert_name
```

Displays:

-   Triggered alerts
-   Detection frequency

------------------------------------------------------------------------

# Dashboard 2: Endpoint Monitoring

## Purpose

Monitor Windows endpoint activity.

## Panels

------------------------------------------------------------------------

## Process Creation

Source:

    Sysmon Event ID 1

Query:

``` spl
index=windows
| spath
| search "Event.System.EventID"=1
| stats count by Image
| sort -count
```

Shows:

-   Most executed processes
-   Process activity baseline

------------------------------------------------------------------------

## Top Users

Query:

``` spl
index=windows
| spath
| stats count by User
| sort -count
```

Shows:

-   Active users
-   Account activity

------------------------------------------------------------------------

# Dashboard 3: Network Monitoring

## Purpose

Visualize endpoint network activity.

## Panels

------------------------------------------------------------------------

## Network Connections

Source:

    Sysmon Event ID 3

Query:

``` spl
index=windows
| spath
| search "Event.System.EventID"=3
| stats count by DestinationIp DestinationPort
| sort -count
```

Shows:

-   External communication
-   Destination analysis

------------------------------------------------------------------------

## PowerShell Network Activity

Query:

``` spl
index=windows
| spath
| search Image="*\\powershell.exe"
| stats count by DestinationIp DestinationPort
```

Shows:

-   PowerShell connections
-   Possible suspicious activity

------------------------------------------------------------------------

# Dashboard 4: DNS Monitoring

## Purpose

Monitor DNS activity from endpoints.

## Panels

------------------------------------------------------------------------

## DNS Queries

Source:

    Sysmon Event ID 22

Query:

``` spl
index=windows
| spath
| stats count by QueryName
| sort -count
```

Shows:

-   Requested domains
-   DNS activity patterns

------------------------------------------------------------------------

## PowerShell DNS Queries

Query:

``` spl
index=windows
| spath
| search Image="*\\powershell.exe"
| stats count by QueryName
```

Shows:

-   PowerShell DNS activity
-   Potential C2 indicators

------------------------------------------------------------------------

# Dashboard 5: Registry Persistence Monitoring

## Purpose

Monitor persistence attempts.

Source:

    Sysmon Event ID 13

Query:

``` spl
index=windows
| spath
| search TargetObject="*\\CurrentVersion\\Run*"
| stats count by TargetObject Image
```

Shows:

-   Modified Run Keys
-   Responsible processes

------------------------------------------------------------------------

# Dashboard 6: Detection Engineering Metrics

## Purpose

Measure detection coverage.

## Panels

------------------------------------------------------------------------

## Detection Count

Query:

``` spl
index=windows
| stats count by EventID
```

------------------------------------------------------------------------

## Detection Coverage

Example:

  Detection            Status
  -------------------- --------
  Whoami Execution     Active
  Registry Run Key     Active
  PowerShell DNS       Active
  PowerShell Network   Active

------------------------------------------------------------------------

# Recommended Dashboard Layout

    +--------------------------------+
    | Security Overview              |
    +--------------------------------+

    +-------------+------------------+
    | Events      | Alerts           |
    +-------------+------------------+

    +-------------+------------------+
    | Processes   | Users            |
    +-------------+------------------+

    +-------------+------------------+
    | Network     | DNS              |
    +-------------+------------------+

    +-------------+------------------+
    | Persistence | Threat Hunting   |
    +-------------+------------------+

------------------------------------------------------------------------

# Dashboard Improvements

Future additions:

-   GeoIP visualization
-   Asset inventory
-   Threat intelligence enrichment
-   Risk scoring
-   MITRE ATT&CK heatmap
-   Automated investigation panels

------------------------------------------------------------------------

# Current Dashboard Status

Implemented:

\[x\] Splunk data ingestion\
\[x\] Sysmon telemetry\
\[x\] Detection searches\
\[x\] Alerting\
\[x\] Threat hunting queries

Next:

-   Build dashboards in Splunk Web
-   Add screenshots
-   Document panels in GitHub
