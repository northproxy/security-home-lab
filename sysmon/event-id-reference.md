# Sysmon Event ID Reference

Quick reference for Sysmon event IDs, and which ones are actually enabled in this lab's `sysmon/sysmon-config.xml`.

## Enabled in This Lab

| Event ID | Name | Used By |
|---:|---|---|
| 1 | Process Creation | Whoami Execution detection (T1033) |
| 3 | Network Connection | PowerShell Network Connection detection (T1071) |
| 13 | Registry Value Set | Registry Run Key detection (T1547.001) |
| 22 | DNS Query | PowerShell DNS Query detection (T1071.004) |

Each of the above is further filtered in `sysmon-config.xml` to only the process names relevant to the four core detections (`powershell.exe`, `cmd.exe`, `whoami.exe`) — see Section 3/5 of `PROJECT.md` for why this is intentionally narrow right now.

## Not Yet Enabled (Common Sysmon Event IDs, For Reference)

| Event ID | Name | Typical Use | Status in This Lab |
|---:|---|---|---|
| 2 | File Creation Time Changed | Timestomping detection | Not enabled |
| 4 | Sysmon Service State Changed | Service health monitoring | Not enabled |
| 5 | Process Terminated | Process lifecycle tracking | Not enabled |
| 6 | Driver Loaded | Kernel driver monitoring | Not enabled |
| 7 | Image Loaded | DLL/module load monitoring | Not enabled |
| 8 | CreateRemoteThread | Process injection detection | Not enabled |
| 9 | RawAccessRead | Raw disk read (credential dumping) | Not enabled |
| 10 | ProcessAccess | LSASS access, credential theft | Not enabled |
| 11 | File Create | New file/executable creation | Referenced conceptually in `docs/09-threat-hunting-queries.md`, **not actually enabled in `sysmon-config.xml`** — see note below |
| 12/13/14 | Registry Event (Create/Delete/Rename) | Persistence, tampering | 13 (Value Set) enabled; 12/14 not enabled |
| 15 | FileCreateStreamHash | Alternate data stream monitoring | Not enabled |
| 17/18 | Pipe Created/Connected | Named pipe abuse (lateral movement) | Not enabled |
| 19–21 | WMI Event Filter/Consumer/Binding | WMI persistence | Not enabled |
| 23 | File Delete (archived) | Anti-forensics detection | Not enabled |
| 24 | Clipboard Change | Data exfiltration hints | Not enabled |
| 25 | Process Tampering | Process hollowing/herpaderping | Not enabled |
| 26 | File Delete Logged | File deletion tracking | Not enabled |

## Known Inconsistency To Fix

`docs/09-threat-hunting-queries.md` lists a "New Executable File Creation Hunt" against Sysmon **Event ID 11** and marks File Creation as "Implemented" in its coverage table. The current `sysmon-config.xml` does **not** include a `<FileCreate>` block, so that hunt query will not return results against this lab's actual telemetry. Either:

- add a `<FileCreate onmatch="include">` section to `sysmon-config.xml` (scoped to `.exe`/script extensions to avoid excessive noise), and validate it end-to-end, or
- update `docs/09-threat-hunting-queries.md` to mark File Creation hunting as "Planned" instead of "Implemented" until that's done.

## Future Expansion Candidates

Priority order if/when the Sysmon config is broadened (see `PROJECT.md` Section 3):

1. Event ID 11 (File Create) — closes the gap above, supports LOLBins/dropper detection
2. Event ID 10 (ProcessAccess) — enables LSASS access / credential-theft detection
3. Event ID 7 (Image Loaded) — enables DLL sideloading detection
4. Event ID 8 (CreateRemoteThread) — enables process injection detection