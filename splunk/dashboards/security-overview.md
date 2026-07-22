# Security Overview Dashboard

This is the implementation reference for "Dashboard 1: Executive Security Overview" described conceptually in `docs/10-security-dashboard-design.md`. That doc covers all six planned dashboards; this file holds the concrete Splunk Simple XML and build notes for the one dashboard actually built in the lab.

## Purpose

Single-pane view of endpoint telemetry health and detection activity, for a quick "is the lab pipeline healthy" check.

## Panels

| Panel | Query | Shows |
|---|---|---|
| Total Events | `index=windows \| stats count` | Overall telemetry volume |
| Sysmon Event Distribution | `index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" \| spath \| stats count by "Event.System.EventID"` | Which Sysmon event types are flowing in |
| Triggered Alerts (24h) | `index=windows EventCode IN (1,3,13,22) earliest=-24h \| stats count by EventCode` | Rough proxy for alert-relevant activity, since a dedicated `index=_alerts` is not configured in this lab |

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
          <query>index=windows EventCode IN (1,3,13,22) earliest=-24h | stats count by EventCode</query>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

## Status

- [x] Panels defined
- [x] Queries validated against lab data
- [ ] Screenshot captured for `screenshots/splunk/` evidence set
- [ ] Dashboards 2–6 from `docs/10-security-dashboard-design.md` (Endpoint, Network, DNS, Registry, Detection Metrics) — design only, not yet built in Splunk Web

## Known Limitation

There is no real `index=_alerts` in this lab (that index name in `docs/10` is illustrative). The "Triggered Alerts" panel above uses a proxy query against `index=windows` instead. A more accurate version would query Splunk's internal `_audit`/alert-tracking data or a dedicated summary index — noted here as a future improvement rather than silently glossed over.