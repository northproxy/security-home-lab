# Saved Searches / Scheduled Alerts

This document describes the scheduled Splunk alerts configured for the Security Home Lab's four core detections. It mirrors what is configured in Splunk Web (Settings → Searches, reports, and alerts) — the underlying `savedsearches.conf` lives on the Splunk server itself and is not included in this repository.

For the full SPL query logic and environment notes, see `detections/spl/queries.md`. For proof these alerts fired, see `reports/alerts_validation-results.md`.

**Environment note:** these searches use `spath` + `eval`/`mvindex` to pull fields out of raw Sysmon XML, since no field-extraction add-on is installed (see `splunk/props.conf`). A simplified form like `index=windows EventCode=1 Image="*\whoami.exe"` will not return results in this environment — use the full queries below.

---

## Alert 1: Whoami Execution Detected

- **Search**:
  ```spl
  index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-5m
  | spath
  | search "Event.System.EventID"=1
  | eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
  | eval Image=mvindex(values,mvfind(names,"^Image$"))
  | eval CommandLine=mvindex(values,mvfind(names,"^CommandLine$"))
  | eval User=mvindex(values,mvfind(names,"^User$"))
  | eval ParentImage=mvindex(values,mvfind(names,"^ParentImage$"))
  | search Image="*\\whoami.exe"
  | table _time host User Image CommandLine ParentImage
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Low
- **MITRE ATT&CK**: T1033

## Alert 2: Registry Run Key Modification Detected

- **Search**:
  ```spl
  index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-5m
  | spath
  | search "Event.System.EventID"=13
  | eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
  | eval Image=mvindex(values,mvfind(names,"^Image$"))
  | eval TargetObject=mvindex(values,mvfind(names,"^TargetObject$"))
  | eval Details=mvindex(values,mvfind(names,"^Details$"))
  | search TargetObject="*\\Software\\Microsoft\\Windows\\CurrentVersion\\Run\\*"
  | table _time host Image TargetObject Details
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Medium
- **MITRE ATT&CK**: T1547.001

## Alert 3: PowerShell DNS Query Detected

- **Search**:
  ```spl
  index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-5m
  | spath
  | search "Event.System.EventID"=22
  | eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
  | eval Image=mvindex(values,mvfind(names,"^Image$"))
  | eval QueryName=mvindex(values,mvfind(names,"^QueryName$"))
  | eval QueryResults=mvindex(values,mvfind(names,"^QueryResults$"))
  | search Image="*\\powershell.exe"
  | table _time host Image QueryName QueryResults
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Medium
- **MITRE ATT&CK**: T1071.004

## Alert 4: PowerShell Network Connection Detected

- **Search**:
  ```spl
  index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" earliest=-5m
  | spath
  | search "Event.System.EventID"=3
  | eval names='Event.EventData.Data{@Name}', values='Event.EventData.Data'
  | eval Image=mvindex(values,mvfind(names,"^Image$"))
  | eval SourceIp=mvindex(values,mvfind(names,"^SourceIp$"))
  | eval DestinationIp=mvindex(values,mvfind(names,"^DestinationIp$"))
  | eval DestinationPort=mvindex(values,mvfind(names,"^DestinationPort$"))
  | eval Protocol=mvindex(values,mvfind(names,"^Protocol$"))
  | search Image="*\\powershell.exe"
  | table _time host Image Protocol SourceIp DestinationIp DestinationPort
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Medium
- **MITRE ATT&CK**: T1071

---

## Notes on Tuning

- All four alerts currently use a 5-minute polling window, which is appropriate for a low-volume home lab but would need adjustment (and deduplication logic) at higher event volumes.
- None of these alerts currently have suppression/throttling configured, so repeated triggering activity (e.g. running `whoami` twice in a row) produces multiple alert entries. This is called out here rather than silently left as a gap — see `docs/04-lessons-learned.md` for related notes.
- The `spath`/`eval`/`mvindex` extraction in every search above runs at search-time on every execution. If alert volume grows, revisit `splunk/props.conf`/`transforms.conf` and consider installing a proper Sysmon field-extraction add-on so extraction happens once at index-time instead of on every 5-minute run.
- Future improvement: move from "Add to Triggered Alerts" to a richer action (e.g. email, webhook) once the lab includes a SOAR/enrichment step.
