# Security Home Lab – SIEM Detection Lab mit Splunk Free

Ein kleines, praktisches Home-Lab zum Erlernen von SIEM-Grundlagen, Log-Sammlung und Detection Engineering – basierend auf **Splunk Free**.

Ziel: Angriffe simulieren, Logs sammeln, in Splunk sichtbar machen und einfache Detections (Suchen/Dashboards) bauen – dokumentiert wie ein Mini-Projektbericht.

---

## Scope

**In Scope**
- Aufbau einer isolierten Lab-Umgebung (VMs, kein Zugriff aufs Heimnetz)
- Splunk Free als zentrales Log-Ziel (Indexer + Search Head in einem)
- Ein Windows-Client als "Opfer" mit Sysmon-Logging
- Ein Kali-Linux-Host als "Angreifer"
- Log-Forwarding via Splunk Universal Forwarder
- 3–5 einfache Detection-Use-Cases (SPL-Suchen), gemappt auf MITRE ATT&CK
- Dokumentation des kompletten Ablaufs inkl. Screenshots

**Out of Scope**
- Produktions- oder Enterprise-Security-Setup
- Splunk Enterprise Security (SIEM-App) – nicht in Splunk Free enthalten
- Automatisierte Alerting/Scheduled Searches (in Splunk Free **nicht** verfügbar, siehe Limitierungen)
- Internet-exponierte Systeme

---

## Splunk Free – wichtige Limitierungen

| Einschränkung | Auswirkung im Lab |
|---|---|
| Max. 500 MB Indexierung/Tag | Für ein Home-Lab locker ausreichend |
| Keine Scheduled Searches / Alerts | Detections werden manuell per Suche ausgeführt statt automatisch zu alarmieren |
| Keine Benutzerverwaltung/Rollen | Nur 1 Admin-User, kein Multi-User-Setup |
| Kein verteiltes Suchen (Search Head Clustering) | Single-Instance-Setup reicht |

Das ist für ein Lernprojekt völlig ausreichend und bewusst gewählt, um kostenlos zu bleiben.

---

## Repo-Struktur

```
security-home-lab/
├── README.md                  ← diese Datei
├── docs/
│   ├── 01-plan.md             ← Zielsetzung, Threat Model, Anforderungen
│   ├── 02-architektur.md      ← Netzwerk-/VM-Diagramm, Komponenten
│   ├── 03-setup-guide.md      ← Schritt-für-Schritt-Aufbau
│   └── 04-lessons-learned.md  ← Ergebnisse, Probleme, nächste Schritte
├── detections/
│   └── spl-queries.md         ← fertige SPL-Suchen + MITRE-ATT&CK-Mapping
├── screenshots/                ← Belege (Splunk-Dashboards, Angriffe etc.)
└── .gitignore
```

---

## Quick Start

1. Lies [`docs/01-plan.md`](docs/01-plan.md) für den Kontext
2. Baue die Umgebung nach [`docs/02-architektur.md`](docs/02-architektur.md) auf
3. Folge [`docs/03-setup-guide.md`](docs/03-setup-guide.md) Schritt für Schritt
4. Teste die Detections aus [`detections/spl-queries.md`](detections/spl-queries.md)
5. Dokumentiere deine Ergebnisse in `docs/04-lessons-learned.md`

---

## Verwendete Tools

- **VirtualBox / VMware** – Virtualisierung
- **Splunk Free** – SIEM / Log-Analyse
- **Splunk Universal Forwarder** – Log-Transport
- **Sysmon** – erweiterte Windows-Telemetrie
- **Kali Linux** – Angriffssimulation
- **Atomic Red Team** (optional) – standardisierte, MITRE-ATT&CK-gemappte Angriffstests

---

## Lizenz / Haftungsausschluss

Nur für Lern- und Demonstrationszwecke im eigenen, isolierten Netzwerk. Keine Angriffe gegen Systeme durchführen, für die keine ausdrückliche Erlaubnis besteht.
