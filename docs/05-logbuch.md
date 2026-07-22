# 05 -- Logbuch

## Projektfortschritt

### Schritt 1: Lab Setup

Status: Abgeschlossen

Ergebnis: - Windows 11 bereitgestellt - Sysmon installiert - Splunk
Integration funktioniert

### Schritt 2: Telemetrie Validation

Status: Abgeschlossen

Getestete Sysmon Events:

-   Event ID 1 Process Creation
-   Event ID 3 Network Connection
-   Event ID 13 Registry Modification
-   Event ID 22 DNS Query

### Schritt 3: Detection Engineering

Status: Abgeschlossen

Implementierte Detection:

-   Whoami Execution
-   Registry Run Key Modification
-   PowerShell DNS Query
-   PowerShell Network Connection

### Schritt 4: Dokumentation

Status: Aktiv

Erstellt:

-   README
-   MITRE Mapping
-   Detection Dokumentation
-   Lessons Learned
