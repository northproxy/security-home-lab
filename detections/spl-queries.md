# Detection-Suchen (SPL)

Alle Suchen gehen von Index `winlogs` aus. Passe Feldnamen ggf. an dein Sourcetype-Mapping an.

---

## 1. Brute-Force / Failed Logons

**MITRE ATT&CK:** T1110 – Brute Force

```spl
index=winlogs sourcetype=WinEventLog:Security EventCode=4625
| stats count by Account_Name, Source_Network_Address
| where count > 10
```

**Logik:** Mehr als 10 fehlgeschlagene Logins von derselben Quelle/Account innerhalb des Suchzeitraums → möglicher Brute-Force-Versuch.

---

## 2. Erfolgreicher Login nach vielen Fehlversuchen

**MITRE ATT&CK:** T1110 + T1078 – Valid Accounts

```spl
index=winlogs sourcetype=WinEventLog:Security (EventCode=4625 OR EventCode=4624)
| transaction Account_Name maxspan=10m
| where mvcount(EventCode)>1 AND searchmatch("4625") AND searchmatch("4624")
```

**Logik:** Fehlgeschlagene Logins gefolgt von einem erfolgreichen Login innerhalb von 10 Minuten – klassisches Muster für erfolgreichen Brute-Force.

---

## 3. Verdächtige PowerShell Command Line (Download Cradle)

**MITRE ATT&CK:** T1059.001 – PowerShell

```spl
index=winlogs sourcetype="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*powershell.exe*" (CommandLine="*DownloadString*" OR CommandLine="*IEX*" OR CommandLine="*-enc*")
| table _time, User, CommandLine, ParentImage
```

**Logik:** PowerShell-Prozesse mit typischen Verschleierungs-/Download-Mustern in der Kommandozeile.

---

## 4. Verdächtige Remote-Ausführung (z.B. PsExec-artig)

**MITRE ATT&CK:** T1021.002 – SMB/Windows Admin Shares, T1569.002 – Service Execution

```spl
index=winlogs sourcetype="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*psexec*" OR ParentImage="*services.exe*" CommandLine="*\\\\*"
| table _time, User, Image, CommandLine, ParentImage
```

**Logik:** Prozesse, die typisch für PsExec-artige Remote-Ausführung über administrative Shares sind.

---

## 5. Netzwerk-Scan-Erkennung (viele Verbindungen von einer Quelle)

**MITRE ATT&CK:** T1046 – Network Service Discovery

```spl
index=winlogs sourcetype="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| stats dc(DestinationPort) as unique_ports by SourceIp
| where unique_ports > 15
```

**Logik:** Eine Quelle, die in kurzer Zeit viele unterschiedliche Ports kontaktiert → typisches Scan-Verhalten.

---

## Erweiterungsideen

- Suchen als Dashboards zusammenfassen (`Dashboards → Create New Dashboard`)
- MITRE ATT&CK Navigator nutzen, um abgedeckte Techniken zu visualisieren
- Weitere Log-Quellen ergänzen: DNS-Logs, Firewall-Logs, Sysmon Event ID 11 (File Create) für Ransomware-Simulation
