# 03_2 -- Setup Guide Detailed

# Security Home Lab -- Complete Installation Guide

## Purpose

This document describes the complete installation and configuration
process of the Security Home Lab.

The goal is to build a working detection engineering environment:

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
    index=windows
            |
            |
    Detection Rules & Alerts

------------------------------------------------------------------------

# 1. Lab Architecture

## Virtual Machines

  VM               Purpose                        IP
  ---------------- ------------------------------ ----------------
  SIEM-Splunk      Splunk Enterprise Server       192.168.56.30
  Client-Windows   Security Monitoring Endpoint   192.168.56.10
  Attacker-Kali    Testing Environment            192.168.56.104

Network:

-   Adapter 1: NAT (Internet access)
-   Adapter 2: Host-only network (Lab communication)

------------------------------------------------------------------------

# 2. Host Preparation

## Recommended Structure

    SecurityLab/

    ├── 00-Downloads/
    │
    ├── 01-VMs/
    │
    ├── 02-Configs/
    │
    ├── 03-Screenshots/
    │
    ├── 04-Notes/
    │
    └── 05-GitHub-Project/

Keep credentials, IP plans and temporary notes outside GitHub.

------------------------------------------------------------------------

# 3. VirtualBox Installation

Install:

-   Oracle VirtualBox
-   Extension Pack (optional)

Configure:

    Default VM Location:
    SecurityLab/01-VMs

Create Host-only network:

    192.168.56.0/24

------------------------------------------------------------------------

# 4. Splunk Enterprise Server

## VM Requirements

Ubuntu Server:

-   RAM: 6 GB
-   CPU: 2
-   Disk: 40 GB

Network:

    Host-only IP:
    192.168.56.30

## Install Splunk

Install package:

    splunk-10.4.1-linux-amd64.deb

Install:

``` bash
sudo dpkg -i splunk.deb
```

Start:

``` bash
sudo /opt/splunk/bin/splunk start --accept-license
```

Enable startup:

``` bash
sudo /opt/splunk/bin/splunk enable boot-start
```

Web interface:

    http://192.168.56.30:8000

------------------------------------------------------------------------

# 5. Configure Splunk Receiver

Enable receiving:

    Settings
    → Forwarding and Receiving
    → Configure Receiving
    → New Port

Port:

    9997

Verify:

``` bash
ss -tulpn | grep 9997
```

Expected:

    LISTEN 0.0.0.0:9997

------------------------------------------------------------------------

# 6. Create Windows Index

Create index:

    windows

All Windows and Sysmon events will be stored here.

Validation:

``` spl
index=windows
```

------------------------------------------------------------------------

# 7. Windows 11 Client VM

Requirements:

-   Windows 11 Pro
-   RAM: 4 GB
-   CPU: 2
-   Disk: 80 GB
-   TPM 2.0
-   Secure Boot

Network:

    IP:
    192.168.56.10

Test connection:

PowerShell:

``` powershell
ping 192.168.56.30
```

------------------------------------------------------------------------

# 8. Install VirtualBox Guest Additions

Install inside Windows:

    VBoxWindowsAdditions.exe

Enable:

-   Shared folders
-   Clipboard sharing

Restart VM.

------------------------------------------------------------------------

# 9. Install Sysmon

Download:

Microsoft Sysinternals Sysmon

Install:

``` powershell
Sysmon64.exe -accepteula -i
```

Verify:

``` powershell
Get-Service Sysmon64
```

Expected:

    Running

------------------------------------------------------------------------

# 10. Configure Sysmon

Apply configuration:

``` powershell
Sysmon64.exe -c sysmonconfig-export.xml
```

Recommended:

-   SwiftOnSecurity Sysmon configuration

Important events:

  Event ID   Description
  ---------- -----------------------
  1          Process Creation
  3          Network Connection
  11         File Creation
  13         Registry Modification
  22         DNS Query

------------------------------------------------------------------------

# 11. Install Splunk Universal Forwarder

Version:

    Splunk Universal Forwarder 10.4.1 x64

Install:

    C:\Program Files\SplunkUniversalForwarder

Receiver:

    192.168.56.30:9997

------------------------------------------------------------------------

# 12. Configure inputs.conf

Location:

    C:\Program Files\SplunkUniversalForwarder\etc\apps\SplunkUniversalForwarder\local\inputs.conf

Configuration:

``` ini
[WinEventLog://Application]
disabled = false
index = windows

[WinEventLog://Security]
disabled = false
index = windows

[WinEventLog://System]
disabled = false
index = windows

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
index = windows
renderXml = true
```

Restart:

``` powershell
Restart-Service SplunkForwarder
```

------------------------------------------------------------------------

# 13. Fix Sysmon Permissions

If Forwarder cannot read Sysmon:

Add service account:

``` powershell
Add-LocalGroupMember `
-Group "Event Log Readers" `
-Member "NT SERVICE\SplunkForwarder"
```

Restart Forwarder.

------------------------------------------------------------------------

# 14. Validate Data Flow

Splunk:

``` spl
index=windows
```

Check sources:

``` spl
index=windows
| stats count by source
```

Expected:

    WinEventLog:Application
    WinEventLog:Security
    WinEventLog:System
    WinEventLog:Microsoft-Windows-Sysmon/Operational

------------------------------------------------------------------------

# 15. Kali Linux Setup

Purpose:

-   Security testing
-   Network validation
-   Safe simulations

Network:

    Host-only:
    192.168.56.104

    NAT:
    Internet access

Update:

``` bash
sudo apt update
sudo apt full-upgrade -y
```

Tools:

    nmap
    metasploit
    python
    git
    curl
    ssh

Hostname:

    kali-attacker

Timezone:

    Europe/Vienna

------------------------------------------------------------------------

# 16. Detection Validation

Validated tests:

## Whoami

Command:

``` powershell
whoami
```

Sysmon:

    Event ID 1

MITRE:

    T1033

------------------------------------------------------------------------

## Registry Run Key

Create:

``` powershell
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v SecurityLabTest /t REG_SZ /d "notepad.exe"
```

Sysmon:

    Event ID 13

MITRE:

    T1547.001

Remove after test.

------------------------------------------------------------------------

## PowerShell DNS

Test:

``` powershell
Resolve-DnsName example.com
```

Sysmon:

    Event ID 22

------------------------------------------------------------------------

## PowerShell Network

Test:

``` powershell
curl https://example.com
```

Sysmon:

    Event ID 3

------------------------------------------------------------------------

# 17. Snapshots

Create snapshots after successful stages:

    Windows - Sysmon Installed
    Windows - Forwarder Working
    Splunk - Receiver Ready
    Kali - Baseline

------------------------------------------------------------------------

# 18. Current Completed State

Completed:

\[x\] Virtual infrastructure\
\[x\] Splunk Enterprise\
\[x\] Windows Endpoint\
\[x\] Sysmon\
\[x\] Universal Forwarder\
\[x\] Sysmon ingestion\
\[x\] Splunk index windows\
\[x\] Detection validation\
\[x\] Alerts created\
\[x\] MITRE mapping

Next:

-   Additional detections
-   Sigma rules
-   Dashboards
-   Threat hunting queries
