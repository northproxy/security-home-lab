# Security Overview Dashboard

This is the implementation reference for "Dashboard 1: Executive Security Overview" described conceptually in `docs/10-security-dashboard-design.md`. That doc covers all six planned dashboards; this file holds the concrete Splunk Simple XML and build notes for the one dashboard actually built in the lab.

## Purpose

Single-pane view of endpoint telemetry health and detection activity, for a quick "is the lab pipeline healthy" check.

## Panels

| Panel | Query | Shows |
|---|---|---|
| Total Events | `index=windows \| stats count` | Overall telemetry volume |
| Sysmon Event Distribution | `index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" \| spath \| stats count by "Event.System.EventID"` | Which Sysmon event types are flowing in |
| Detection-Relevant Activity (24h) | `index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" \| spath \| search "Event.System.EventID" IN (1,3,13,22) \| stats count by "Event.System.EventID" \| sort "Event.System.EventID"` | Counts Sysmon events relevant to the four validated core detections; this is activity telemetry, not a count of triggered Splunk alerts |

## Simple XML

```xml
<dashboard version="1.1">
  <label>Security Overview</label>
  <row>
    <panel>
      <single>
        <title>Total Events</title>
        <search>
          <query>index=windows | stats count</query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
      </single>
    </panel>
    <panel>
      <chart>
        <title>Sysmon Event Distribution</title>
        <search>
          <query>index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" | spath | stats count by "Event.System.EventID"</query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">pie</option>
      </chart>
    </panel>
  </row>
  <row>
    <panel>
      <table>
        <title>Detection-Relevant Activity (24h)</title>
        <search>
          <query>index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" | spath | search "Event.System.EventID" IN (1,3,13,22) | stats count by "Event.System.EventID" | sort "Event.System.EventID"</query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Validation

The revised **Detection-Relevant Activity (24h)** query was validated against live Splunk data on 2026-09-08.

Observed counts for the previous 24 hours:

| Sysmon Event ID | Count |
|---:|---:|
| 1 | 832 |
| 3 | 20 |
| 13 | 371 |
| 22 | 37 |

This confirms that `Event.System.EventID` is available after `spath` and that the dashboard no longer relies on the unavailable top-level `EventCode` field.

## Status

- [x] Panels defined
- [x] Queries validated against lab data
- [ ] Screenshot captured for `screenshots/splunk/` evidence set
- [ ] Dashboards 2–6 from `docs/10-security-dashboard-design.md` (Endpoint, Network, DNS, Registry, Detection Metrics) — design only, not yet built in Splunk Web

## Known Limitation

There is no real `index=_alerts` in this lab (that index name in `docs/10` is illustrative). The **Detection-Relevant Activity (24h)** panel therefore counts Sysmon Event IDs 1, 3, 13, and 22 in `index=windows`; it is intentionally described as telemetry activity rather than as triggered-alert history. A future version could add a separate panel backed by Splunk internal alert-tracking data or a dedicated summary index.