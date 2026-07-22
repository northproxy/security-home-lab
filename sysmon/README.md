# Sysmon Configuration

This folder contains the Sysmon configuration used in the Security Home Lab.

Purpose:

- Collect endpoint telemetry
- Support Splunk ingestion
- Enable detection engineering use cases


## Enabled Telemetry

| Event ID | Purpose |
|-|-|
|1|Process Creation|
|3|Network Connection|
|13|Registry Modification|
|22|DNS Query|


## Detection Mapping

|Detection|Event ID|
|-|-|
|Whoami Execution|1|
|PowerShell Network|3|
|Registry Persistence|13|
|PowerShell DNS|22|





---



sysmon-config.xml — это конфигурационный файл Sysmon, который определяет, какие события Windows Sysmon будет собирать и отправлять в Event Log.

В твоём проекте он будет выполнять роль документированного источника telemetry configuration.

Сейчас у тебя detections построены вокруг:

Process Creation → Event ID 1
Network Connection → Event ID 3
Registry Modification → Event ID 13
DNS Query → Event ID 22

Значит sysmon-config.xml должен как минимум включать эти события.

Что это даст твоему проекту
Event ID 1 — Process Creation

Собирает:

Process started
Parent process
Command line
User
Hash

Пример:

powershell.exe -ExecutionPolicy Bypass

Используется:

Detection:

whoami-execution.md
Event ID 3 — Network Connection

Собирает:

Source process
Destination IP
Destination Port
Protocol

Пример:

powershell.exe
        |
        |
192.168.56.104:443

Используется:

powershell-network.md
Event ID 13 — Registry Event

Собирает изменения:

Registry key
Registry value
Process
User

Например:

HKCU\Software\Microsoft\
Windows\CurrentVersion\Run

Используется:

registry-run-key.md
Event ID 22 — DNS Query

Собирает:

DNS query
Process
User
Query name

Например:

powershell.exe

example.com

Используется:

powershell-dns.md