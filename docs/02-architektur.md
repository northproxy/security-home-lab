# 02 -- Architektur

## Übersicht

    Windows 11 Endpoint
            |
            |
          Sysmon
            |
            |
    Splunk Universal Forwarder
            |
            |
    Splunk Enterprise
            |
            |
    Index: windows
            |
            |
    Detection Alerts

## Komponenten

### Windows 11 Endpoint

Rolle: - Endpoint Telemetrie - Ausführung von Tests - Generierung von
Security Events

Komponenten: - Sysmon - Splunk Universal Forwarder

### Splunk Server

Rolle: - Log Ingestion - Suche mit SPL - Detection Alerts

### Netzwerk

Das Lab läuft in einer isolierten virtuellen Umgebung.

Empfehlung: - Host-only Netzwerk - Kein Bridge Mode - Keine Verbindung
zum Produktivnetz

## Datenfluss

1.  Aktivität erzeugt Windows Events
2.  Sysmon sammelt detaillierte Telemetrie
3.  Universal Forwarder sendet Events
4.  Splunk schreibt Daten in `index=windows`
5.  Detection Rules analysieren Events
6.  Alerts werden ausgelöst
