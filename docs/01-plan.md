# 01 -- Plan

## Ziel des Projekts

Aufbau eines vollständigen Windows Security Home Labs zur Demonstration
von Endpoint Monitoring, Detection Engineering und SIEM-Workflows.

Das Lab zeigt den kompletten Ablauf:

-   Telemetrie erfassen
-   Events zentral sammeln
-   Detection Rules entwickeln
-   MITRE ATT&CK Mapping durchführen
-   Ergebnisse dokumentieren

## Lernziele

-   Splunk Indexing und SPL
-   Splunk Universal Forwarder
-   Windows Security Logging
-   Sysmon Telemetrie
-   Detection Engineering Workflow
-   MITRE ATT&CK Mapping

## Aktueller Projektstatus

Abgeschlossen:

-   Windows 11 Endpoint eingerichtet
-   Sysmon installiert und getestet
-   Splunk Universal Forwarder eingerichtet
-   Events in Splunk Index `windows` sichtbar
-   Sysmon Event IDs 1, 3, 13 und 22 validiert
-   Vier Detection Use Cases erfolgreich getestet

## Implementierte Detection Use Cases

  Detection                       Sysmon Event   MITRE
  ------------------------------- -------------- -----------
  Whoami Execution                Event ID 1     T1033
  Registry Run Key Modification   Event ID 13    T1547.001
  PowerShell DNS Query            Event ID 22    T1071.004
  PowerShell Network Connection   Event ID 3     T1071

## Erfolgskriterien

-   [x] Logs werden zentral gesammelt
-   [x] Sysmon Events sind in Splunk sichtbar
-   [x] Detection Rules funktionieren
-   [x] Alerts wurden end-to-end validiert
-   [x] Dokumentation erstellt
