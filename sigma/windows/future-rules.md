# Future Sigma Rules

This file tracks Sigma rules planned beyond the four core detections already stubbed in `sigma/windows/` (`whoami-execution.yml`, `registry-run-key.yml`, `powershell-dns.yml`, `powershell-network.yml` — all currently status: planned, see `sigma/README.md`).

These are **not started**. They're listed here so future work has a backlog instead of being invented ad hoc.

## Candidate Rules

| Rule (planned filename) | MITRE ATT&CK | Depends On |
|---|---|---|
| `powershell-encoded-command.yml` | T1059.001 | **In progress** (Phase 2, started 2026-08-09) — draft rule + SPL query written, pending live validation. See `detections/spl/queries.md` Detection 5 and `sigma/windows/powershell-encoded-command.yml`. |
| `cmd-shell-execution.yml` | T1059.003 | Existing Sysmon Event ID 1 coverage |
| `scheduled-task-creation.yml` | T1053.005 | Requires enabling Sysmon Event ID 1 for `schtasks.exe`/Event ID 4698 from Windows Security log |
| `new-service-creation.yml` | T1543.003 | Requires Windows Security log Event ID 7045 |
| `suspicious-file-creation.yml` | T1105 (Ingress Tool Transfer) | Requires Sysmon Event ID 11 (File Create) — see `sysmon/event-id-reference.md` for the current gap |
| `lsass-access.yml` | T1003.001 | Requires Sysmon Event ID 10 (ProcessAccess) |
| `dll-sideloading.yml` | T1574.002 | Requires Sysmon Event ID 7 (Image Loaded) |

## Process for Adding a Rule Here → Promoting It

1. Confirm the required Sysmon/Windows event source is actually enabled (check `sysmon/event-id-reference.md`).
2. Draft the Sigma rule in `sigma/windows/`.
3. Validate the rule logic against an equivalent SPL query in `detections/spl/queries.md` (or write the SPL query first if it doesn't exist yet).
4. Update the rule's own header from `# Status: planned` to `# Status: validated` only after it has actually caught the test activity.
5. Update `sigma/README.md`, `README.md`, `PROJECT.md`, and `CHANGELOG.md` status tables together — do not update just one and leave the others claiming a different state.