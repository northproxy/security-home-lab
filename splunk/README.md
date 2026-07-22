# Splunk Configuration

This folder documents the Splunk-side configuration used in the Security Home Lab: how endpoint data is ingested, how it is parsed, and which saved searches/alerts run on top of it.

## Contents

| File | Purpose |
|---|---|
| `inputs.conf` | Universal Forwarder input stanzas for Windows Event Log / Sysmon collection |
| `props.conf` | Sourcetype configuration and field extraction settings |
| `transforms.conf` | Field extraction / transform definitions referenced by `props.conf` |
| `saved-searches.md` | Human-readable documentation of the scheduled alerts (the actual `savedsearches.conf` lives on the Splunk server, not in this repo) |
| `dashboards/security-overview.md` | Simple XML source and panel documentation for the Security Overview dashboard |

## Environment

- Index: `windows`
- Data source: Windows 11 endpoint via Splunk Universal Forwarder
- Log channels forwarded:
  - `WinEventLog:Application`
  - `WinEventLog:Security`
  - `WinEventLog:System`
  - `WinEventLog:Microsoft-Windows-Sysmon/Operational`

## Notes

- These `.conf` files reflect the lab configuration as documented in `docs/03_2-setup-guide-detailed.md`. They are provided for reference/reproducibility, not copy-pasted from a live server export.
- No credentials, license keys, or real host identifiers are included, per `SECURITY.md`.
- For the detection logic itself (the actual SPL search strings), see `detections/spl/queries.md`.