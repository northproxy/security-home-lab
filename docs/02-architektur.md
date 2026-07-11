# 02 – Architektur

## Übersicht

```
                     Internes/Host-Only Netzwerk (z.B. 192.168.56.0/24)
                     ┌─────────────────────────────────────────────┐
                     │                                               │
   ┌───────────────┐ │  ┌───────────────────┐   ┌─────────────────┐│
   │  Kali Linux    │ │  │  Windows 10/11     │   │  Splunk Server   ││
   │  "Angreifer"   │─┼─▶│  "Opfer"           │──▶│  (Ubuntu, Free)  ││
   │  .56.20        │ │  │  .56.10            │   │  .56.30          ││
   │                │ │  │  + Sysmon          │   │  + Splunk Free   ││
   └───────────────┘ │  │  + Universal        │   │  Web-UI: :8000   ││
                     │  │    Forwarder        │   │  Empfang: :9997  ││
                     │  └───────────────────┘   └─────────────────┘│
                     └─────────────────────────────────────────────┘
                              Host-PC (VirtualBox)
```

## Komponenten

### 1. Splunk-Server (Ubuntu VM)
- Rolle: Indexer + Search Head (Single Instance)
- Ports: 8000 (Web-UI), 9997 (Empfang von Forwardern), 8089 (Management)
- Empfohlen: 4 GB RAM, 2 vCPUs, 40 GB Disk

### 2. Windows-Client ("Opfer")
- Rolle: liefert Windows-Event-Logs + Sysmon-Telemetrie
- Komponenten: Sysmon + Splunk Universal Forwarder
- Empfohlen: 4 GB RAM, 2 vCPUs, 60 GB Disk

### 3. Kali Linux ("Angreifer")
- Rolle: führt Scans/Angriffe gegen den Windows-Client aus
- Empfohlen: 2 GB RAM, 2 vCPUs, 20 GB Disk

## Netzwerk-Setup

- VirtualBox: **Internes Netzwerk** oder **Host-Only-Adapter** für alle 3 VMs
- Keine Bridge-Verbindung zum echten LAN
- Feste IPs empfohlen (statisch oder DHCP-Reservierung), damit Splunk-Konfiguration stabil bleibt

## Datenfluss

1. Kali greift Windows-Client an (Netzwerk-Scan, Login-Versuche, Tool-Ausführung)
2. Windows erzeugt Events (Security-Log, Sysmon-Log)
3. Universal Forwarder sendet Events an Splunk (Port 9997)
4. Splunk indexiert die Daten in einem eigenen Index (z.B. `winlogs`)
5. Analyse/Detection über die Splunk-Suche (SPL)
