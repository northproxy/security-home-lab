# Saved Searches / Scheduled Alerts

This document describes the scheduled Splunk alerts configured for the Security Home Lab's four core detections. It mirrors what is configured in Splunk Web (Settings → Searches, reports, and alerts) — the underlying `savedsearches.conf` lives on the Splunk server itself and is not included in this repository.

For the SPL query logic itself, see `detections/spl/queries.md`. For proof these alerts fired, see `reports/alerts_validation-results.md`.

---

## Alert 1: Whoami Execution Detected

- **Search**:
  ```spl
  index=windows EventCode=1
  | search Image="*\\whoami.exe"
  | table _time Computer User Image CommandLine
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Low
- **MITRE ATT&CK**: T1033

## Alert 2: Registry Run Key Modification Detected

- **Search**:
  ```spl
  index=windows EventCode=13
  | search TargetObject="*\\CurrentVersion\\Run*"
  | table _time Computer Image TargetObject Details
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Medium
- **MITRE ATT&CK**: T1547.001

## Alert 3: PowerShell DNS Query Detected

- **Search**:
  ```spl
  index=windows EventCode=22
  | search Image="*\\powershell.exe"
  | table _time Computer Image QueryName QueryStatus
  ```
- **Schedule**: Every 5 minutes, over the last 5 minutes
- **Trigger condition**: Number of results > 0
- **Alert action**: Add to Triggered Alerts
- **Severity**: Medium
- **MITRE ATT&CK**: T1071.004

## Alert 4: PowerShell Network Connection Detected

- **Search**:
  ```spl
  index=windows EventCode=3
  | search Image="*\\powershell.exe"
  | table _time Computer Image DestinationIp DestinationPort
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
- Future improvement: move from "Add to Triggered Alerts" to a richer action (e.g. email, webhook) once the lab includes a SOAR/enrichment step.