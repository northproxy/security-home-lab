# Threat Hunting Queries

Working copy of the hunt queries used in the Security Home Lab. The full write-up with objectives and investigation guidance for each hunt lives in `docs/09-threat-hunting-queries.md` — this file is the quick-reference/copy-paste version for actually running the searches in Splunk.

Index: `windows`

The current Splunk configuration requires explicit search-time extraction of Sysmon XML `EventData` fields. The extraction pattern below was validated against live Sysmon Event IDs 1, 3, 13, and 22.

## 1. Suspicious PowerShell Execution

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
Status: **Implemented** (Sysmon Event ID 1 enabled; extraction pattern validated against live data)

## 2. PowerShell Network Hunting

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
Status: **Implemented** (Sysmon Event ID 3 enabled; extraction pattern validated against live data)

## 3. DNS Query Hunting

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
Status: **Implemented** (Sysmon Event ID 22 enabled; extraction pattern validated against live data)

## 4. Registry Persistence Hunting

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
Status: **Implemented** (Sysmon Event ID 13 enabled; extraction pattern validated against live data)

## 5. New Executable File Creation Hunt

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
Status: **Planned, not yet implemented.** This hunt requires Sysmon Event ID 11 (File Create), which is **not currently enabled** in `sysmon/sysmon-config.xml`. Do not report this as "Implemented" until the config is updated and the query has been validated against live data — see `sysmon/event-id-reference.md` for the tracked gap.

## 6. Process Creation Timeline

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| spath
| search "Event.System.EventID"=1
| eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
| eval Image=mvindex(values,mvfind(names,"^Image$"))
| stats count by Image
| sort -count
```
Status: **Implemented** (Sysmon Event ID 1; extraction pattern validated against live data)

## 7. Rare Process Hunting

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
Status: **Implemented** (Sysmon Event ID 1; extraction pattern validated against live data)

## 8. Network Connection Baseline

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
Status: **Implemented** (Sysmon Event ID 3; extraction pattern validated against live data)

Benign background services such as OneDrive may appear in this baseline and should be treated as normal context unless other evidence makes the activity suspicious.

---

## Coverage Summary

| Area | Sysmon Event | Status |
|---|---|---|
| Process Execution | Event ID 1 | Implemented — extraction validated |
| Network Activity | Event ID 3 | Implemented — extraction validated |
| File Creation | Event ID 11 | **Planned — Sysmon config gap, see note above** |
| Registry Changes | Event ID 13 | Implemented — extraction validated |
| DNS Activity | Event ID 22 | Implemented — extraction validated |

## Future Hunting Expansion

- Authentication hunting (failed logon analysis)
- Service creation hunting
- Scheduled task analysis
- LOLBins detection
- Sigma rule conversion (see `sigma/README.md`)
- Threat intelligence enrichment