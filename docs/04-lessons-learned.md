# 04 -- Lessons Learned

## Was hat funktioniert?

-   Windows 11 Endpoint Monitoring
-   Sysmon Integration
-   Splunk Forwarding
-   Detection Engineering Workflow
-   MITRE ATT&CK Mapping

## Herausforderungen

### Event Collection

Problem: Erste Validierung der richtigen Sysmon Events.

Lösung: Events einzeln erzeugt und in Splunk geprüft.

### Detection Tuning

Problem: Generische Events erzeugen viele Treffer.

Lösung: Detection Logic mit relevanten Feldern eingeschränkt.

## Erkenntnisse

-   Telemetriequalität entscheidet über Detection Qualität
-   Sysmon liefert wichtige Endpoint-Daten
-   End-to-end Tests sind notwendig
-   Dokumentation ist Teil des Detection Engineering Prozesses

## Nächste Schritte

-   Sigma Rules erstellen
-   Splunk Dashboards hinzufügen
-   Weitere MITRE Techniques abdecken
