# Sigma Rules

This directory contains Sigma rule equivalents for the four core detection use cases, converted from and validated against the existing SPL detections.

Current status: **implemented and validated**

| Rule | Status | MITRE ATT&CK |
|---|---|---|
| `windows/whoami-execution.yml` | stable | T1033 |
| `windows/registry-run-key.yml` | stable | T1547.001 |
| `windows/powershell-dns.yml` | stable | T1071.004 |
| `windows/powershell-network.yml` | stable | T1071 |

## Validation Method

Each rule was:

1. Converted to SPL using `sigma-cli` with the `pysigma-backend-splunk` plugin (`sigma convert -t splunk -p splunk_windows <rule>.yml`)
2. Confirmed to produce a filter condition matching the corresponding query in `detections/spl/queries.md`
3. Combined with this lab's `spath`/`eval` field-extraction scaffolding (this environment has no Sysmon field-extraction add-on installed — see `splunk/props.conf`) and run against live Splunk data
4. Confirmed to return the same validated events documented in `reports/sysmon_validation-results.md` and `reports/alerts_validation-results.md`

Each rule file's trailing comment records the date this was done and the exact converted filter, so the validation claim is checkable rather than just asserted.

## Reproducing the Validation

```bash
pip install sigma-cli pysigma-backend-splunk
sigma convert -t splunk -p splunk_windows sigma/windows/whoami-execution.yml
```

Take the printed filter, combine it with the `spath`/`eval` extraction shown in `detections/spl/queries.md` for the matching detection, and run it in Splunk against `index=windows`.

## Future Improvements

- Additional Sigma rules beyond the four core detections — see `windows/future-rules.md` for the backlog
- Once a Sysmon field-extraction add-on is installed (see `splunk/props.conf`), revisit whether the spath/eval wrapper step is still needed or whether converted rules can run directly