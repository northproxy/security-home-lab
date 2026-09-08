# 09 -- Threat Hunting Queries

# Security Home Lab Threat Hunting

## Overview

This document contains proactive threat hunting queries developed for
the Security Home Lab.

Unlike detection alerts, threat hunting searches are performed to
discover suspicious activity that may not yet have generated an alert.

The current Splunk configuration does not expose Sysmon `EventData`
values such as `Image`, `CommandLine`, `DestinationIp`, `QueryName`, or
`TargetObject` as top-level searchable fields. These hunts therefore use
`spath` followed by explicit `mvfind` / `mvindex` extraction from the
Sysmon XML structure.

This extraction pattern was validated in Splunk against live Sysmon
Event IDs 1, 3, 13, and 22.

Threat Hunting Workflow:

    Hypothesis
        |
        |
    SPL Query
        |
        |
    Event Analysis
        |
        |
    Validation
        |
        |
    Detection Improvement

------------------------------------------------------------------------

# 1. Suspicious PowerShell Execution Hunt

## Objective

Identify PowerShell activity with suspicious execution patterns.

## Data Source

Sysmon:

    Event ID 1 - Process Creation

Index:

    windows

## Hunting Logic

Look for:

-   PowerShell execution
-   Encoded commands
-   Download activity
-   Hidden windows

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=1
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval CommandLine=mvindex(values,mvfind(names,"^CommandLine$"))
| eval User=mvindex(values,mvfind(names,"^User$"))
| eval ParentImage=mvindex(values,mvfind(names,"^ParentImage$"))
| eval Computer='Event.System.Computer'
| search Image="*\powershell.exe"
| search CommandLine="*-enc*" OR CommandLine="*download*" OR CommandLine="*IEX*"
| table _time Computer User Image CommandLine ParentImage
```

## Investigation

Check:

-   User
-   Parent process
-   Command line
-   Network activity

------------------------------------------------------------------------

# 2. PowerShell Network Hunting

## Objective

Find PowerShell processes communicating externally.

## Data Source

Sysmon:

    Event ID 3 - Network Connection

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=3
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval DestinationIp=mvindex(values,mvfind(names,"^DestinationIp$"))
| eval DestinationPort=mvindex(values,mvfind(names,"^DestinationPort$"))
| eval Protocol=mvindex(values,mvfind(names,"^Protocol$"))
| eval Computer='Event.System.Computer'
| search Image="*\powershell.exe"
| table _time Computer Image DestinationIp DestinationPort Protocol
```

## Investigation

Review:

-   Destination IP
-   Port
-   Frequency
-   User context

Suspicious examples:

-   Unknown external IPs
-   Rare destinations
-   Unexpected ports

------------------------------------------------------------------------

# 3. DNS Query Hunting

## Objective

Identify suspicious DNS activity.

## Data Source

Sysmon:

    Event ID 22 - DNS Query

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=22
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval QueryName=mvindex(values,mvfind(names,"^QueryName$"))
| search Image="*\powershell.exe"
| stats count by QueryName
| sort -count
```

## Investigation

Look for:

-   Rare domains
-   Suspicious naming patterns
-   Newly observed domains

------------------------------------------------------------------------

# 4. Registry Persistence Hunting

## Objective

Find possible persistence mechanisms.

## Data Source

Sysmon:

    Event ID 13 - Registry Value Set

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=13
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval TargetObject=mvindex(values,mvfind(names,"^TargetObject$"))
| eval Details=mvindex(values,mvfind(names,"^Details$"))
| eval User=mvindex(values,mvfind(names,"^User$"))
| eval Computer='Event.System.Computer'
| search TargetObject="*\CurrentVersion\Run*"
| table _time Computer User Image TargetObject Details
```

## Investigation

Check:

-   Modified key
-   Executing process
-   File location
-   User

------------------------------------------------------------------------

# 5. New Executable File Creation Hunt

## Status: Planned — not yet implemented

This hunt requires Sysmon Event ID 11 (File Create), which is **not currently enabled** in `sysmon/sysmon-config.xml` (the current config only covers Event IDs 1, 3, 13, and 22). The query below is documented as a target design, not a validated, working hunt. See `sysmon/event-id-reference.md` for the tracked gap and the plan to close it.

## Objective

Detect suspicious executable creation.

## Data Source

Sysmon:

    Event ID 11 - File Create (not yet enabled in this lab)

## SPL Query (untested against live data)

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=11
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval TargetFilename=mvindex(values,mvfind(names,"^TargetFilename$"))
| eval Computer='Event.System.Computer'
| search TargetFilename="*.exe"
| table _time Computer Image TargetFilename
```

## Investigation

Review (once implemented):

-   File path
-   Parent process
-   User
-   Hash reputation

## To Promote This Hunt to "Implemented"

1. Add a `<FileCreate onmatch="include">` block to `sysmon/sysmon-config.xml`, scoped to reduce noise (e.g. `.exe`, `.dll`, `.ps1`, `.bat` extensions rather than every file write).
2. Regenerate controlled test activity (create a test `.exe` on the endpoint).
3. Confirm the event appears in the Sysmon Operational log and is ingested into `index=windows` in Splunk.
4. Run the SPL query above against that data and confirm results.
5. Update this section's status to "Implemented," and update the coverage table below and `sysmon/event-id-reference.md` to match.

------------------------------------------------------------------------

# 6. Process Creation Timeline

## Objective

Create a timeline of executed processes.

## Data Source

Sysmon:

    Event ID 1

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=1
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| stats count by Image
| sort -count
```

## Use Case

Useful for:

-   Incident investigation
-   Baseline creation
-   Anomaly detection

------------------------------------------------------------------------

# 7. Rare Process Hunting

## Objective

Find uncommon processes on endpoints.

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=1
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval Computer='Event.System.Computer'
| stats count by Image Computer
| sort count
```

## Investigation

Investigate:

-   Rare binaries
-   User directories
-   Temporary folders

------------------------------------------------------------------------

# 8. Network Connection Baseline

## Objective

Understand normal endpoint communication.

## SPL Query

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=3
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| eval DestinationIp=mvindex(values,mvfind(names,"^DestinationIp$"))
| eval DestinationPort=mvindex(values,mvfind(names,"^DestinationPort$"))
| stats count by DestinationIp DestinationPort Image
| sort -count
```

## Use Case

Helps identify:

-   New connections
-   Unexpected applications
-   Possible C2 traffic

Note: benign background services such as OneDrive may produce normal
Sysmon Event ID 3 network activity and should be considered during
baseline analysis.

------------------------------------------------------------------------

# Threat Hunting Coverage

  Area                Sysmon Event   Status
  ------------------- -------------- -------------
  Process Execution   Event ID 1     Implemented and extraction validated
  Network Activity    Event ID 3     Implemented and extraction validated
  File Creation       Event ID 11    Planned — Sysmon config gap, see Section 5 above
  Registry Changes    Event ID 13    Implemented and extraction validated
  DNS Activity        Event ID 22    Implemented and extraction validated

------------------------------------------------------------------------

# Detection Engineering Loop

Threat hunting results can improve detections:

    Threat Hunt
        |
        |
    Suspicious Pattern Found
        |
        |
    Create Detection
        |
        |
    Validate
        |
        |
    Add Alert

------------------------------------------------------------------------

# Future Hunting Expansion

Planned:

-   File Creation hunting (Event ID 11) — close the gap in Section 5 above
-   Authentication hunting
-   Failed login analysis
-   Service creation hunting
-   Scheduled task analysis
-   LOLBins detection
-   Sigma rule conversion
-   Threat intelligence enrichment