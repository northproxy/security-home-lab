# Threat Hunting Queries

Working copy of the hunt queries used in the Security Home Lab. The full write-up with objectives and investigation guidance for each hunt lives in `docs/09-threat-hunting-queries.md` — this file is the quick-reference/copy-paste version for actually running the searches in Splunk.

Index: `windows`

## 1. Suspicious PowerShell Execution

```spl
index=windows
| spath
| search Image="*\\powershell.exe"
| search CommandLine="*-enc*" OR CommandLine="*download*" OR CommandLine="*IEX*"
| table _time Computer User Image CommandLine ParentImage
```
Status: **Implemented** (Sysmon Event ID 1 enabled and filtered to powershell.exe)

## 2. PowerShell Network Hunting

```spl
index=windows
| spath
| search Image="*\\powershell.exe"
| table _time Computer Image DestinationIp DestinationPort Protocol
```
Status: **Implemented** (Sysmon Event ID 3 enabled and filtered to powershell.exe)

## 3. DNS Query Hunting

```spl
index=windows
| spath
| search Image="*\\powershell.exe"
| stats count by QueryName
| sort -count
```
Status: **Implemented** (Sysmon Event ID 22 enabled and filtered to powershell.exe)

## 4. Registry Persistence Hunting

```spl
index=windows
| spath
| search TargetObject="*\\CurrentVersion\\Run*"
| table _time Computer Image TargetObject Details
```
Status: **Implemented** (Sysmon Event ID 13 enabled)

## 5. New Executable File Creation Hunt

```spl
index=windows
| spath
| search TargetFilename="*.exe"
| table _time Computer Image TargetFilename
```
Status: **Planned, not yet implemented.** This hunt requires Sysmon Event ID 11 (File Create), which is **not currently enabled** in `sysmon/sysmon-config.xml`. Do not report this as "Implemented" until the config is updated and the query has been validated against live data — see `sysmon/event-id-reference.md` for the tracked gap.

## 6. Process Creation Timeline

```spl
index=windows
| spath
| stats count by Image
| sort -count
```
Status: **Implemented** (Sysmon Event ID 1)

## 7. Rare Process Hunting

```spl
index=windows
| spath
| stats count by Image Computer
| sort count
```
Status: **Implemented** (Sysmon Event ID 1)

## 8. Network Connection Baseline

```spl
index=windows
| spath
| stats count by DestinationIp DestinationPort Image
| sort -count
```
Status: **Implemented** (Sysmon Event ID 3)

---

## Coverage Summary

| Area | Sysmon Event | Status |
|---|---|---|
| Process Execution | Event ID 1 | Implemented |
| Network Activity | Event ID 3 | Implemented |
| File Creation | Event ID 11 | **Planned — Sysmon config gap, see note above** |
| Registry Changes | Event ID 13 | Implemented |
| DNS Activity | Event ID 22 | Implemented |

## Future Hunting Expansion

- Authentication hunting (failed logon analysis)
- Service creation hunting
- Scheduled task analysis
- LOLBins detection
- Sigma rule conversion (see `sigma/README.md`)
- Threat intelligence enrichment