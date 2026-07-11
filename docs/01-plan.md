# 01 – Plan

## Ziel des Projekts

Ein kleines, aber vollständiges Security-Home-Lab bauen, das zeigt:
- wie man Logs zentral sammelt (SIEM-Grundprinzip)
- wie man einfache Angriffe erkennt (Detection Engineering)
- wie man das Ganze sauber dokumentiert (wichtig fürs Portfolio/Bewerbung)

## Lernziele

- Splunk-Grundlagen: Indexes, Sourcetypes, SPL (Search Processing Language)
- Log-Forwarding-Konzepte (Universal Forwarder, inputs.conf)
- Windows-Security-Logging (Event IDs, Sysmon)
- Mapping von Angriffstechniken auf MITRE ATT&CK
- Grundlegendes Detection Engineering (Suche schreiben → testen → verfeinern)

## Threat Model (vereinfacht)

Angenommener Angreifer: Ein Akteur mit Zugriff auf das interne Netzwerk (z.B. kompromittierter Client), der:
1. Das Netzwerk scannt (z.B. mit nmap)
2. Versucht, sich per Brute-Force anzumelden (z.B. RDP/SMB)
3. Nach erfolgreichem Login verdächtige Prozesse/Tools ausführt (z.B. PsExec, PowerShell-Download-Cradle)

Das Lab soll diese 3 Phasen sichtbar machen.

## Anforderungen

**Hardware**
- Host-PC mit min. 16 GB RAM (empfohlen), min. 100 GB freier Speicherplatz
- Virtualisierung aktiviert im BIOS (VT-x/AMD-V)

**Software**
- VirtualBox oder VMware Workstation Player (kostenlos)
- Splunk Free (Account bei splunk.com nötig)
- Windows 10/11 Evaluierungs-ISO (Microsoft bietet zeitlich begrenzte Eval-ISOs)
- Kali Linux ISO/VM-Image
- Sysmon (Sysinternals) + bekannte Sysmon-Config (z.B. SwiftOnSecurity-Config)
- Splunk Universal Forwarder (Windows-Version)
- Optional: Atomic Red Team für standardisierte Angriffstests

## Netzwerk-Grundprinzip

Alles läuft in einem **isolierten internen Netzwerk** (Host-Only oder internes VirtualBox-Netzwerk) – kein Bridge-Modus, kein Zugriff auf dein echtes Heimnetz.

## Erfolgskriterien

- [ ] Splunk empfängt Logs vom Windows-Client
- [ ] Sysmon-Events (Prozesserstellung, Netzwerkverbindungen) sind in Splunk durchsuchbar
- [ ] Mindestens 3 Angriffe wurden simuliert und in Splunk nachvollzogen
- [ ] Mindestens 3 SPL-Detection-Suchen funktionieren und liefern Treffer
- [ ] Alles ist dokumentiert (Screenshots, Ablauf, Ergebnisse)
