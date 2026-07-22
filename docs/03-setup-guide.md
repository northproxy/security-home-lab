# 03 -- Setup Guide

## Phase 1: Windows Endpoint

Installieren:

-   Windows 11
-   Sysmon
-   Splunk Universal Forwarder

Sysmon Installation:

``` powershell
sysmon64.exe -accepteula -i sysmonconfig.xml
```

## Phase 2: Splunk Forwarding

Universal Forwarder konfigurieren:

-   Ziel: Splunk Server
-   Index: windows

inputs.conf:

``` ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = windows
disabled = false
renderXml = true
```

## Phase 3: Validation

Splunk Query:

``` spl
index=windows
```

Prüfen:

-   Sysmon Events sichtbar
-   Sourcetype korrekt
-   Events kommen kontinuierlich an

## Phase 4: Detection Testing

Getestete Szenarien:

1.  whoami.exe
2.  Registry Run Key Änderung
3.  PowerShell DNS Query
4.  PowerShell Netzwerkverbindung

Alle Tests wurden end-to-end validiert.
