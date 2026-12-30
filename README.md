# Windows Server 2025 Cybersecurity Homelab

## Project Overview

This project documents my journey building a virtualized Windows Server environment for hands-on IT administration and cybersecurity experience.

The goal is to develop practical skills in Active Directory, Windows security, threat detection, endpoint monitoring, SIEM, and vulnerability management.

## Tools & Technologies

- Windows Server 2025
- Windows 11
- Oracle VirtualBox
- Active Directory Domain Services
- DNS
- Group Policy
- PowerShell
- Windows Event Viewer
- Microsoft Sysmon
- Microsoft Sentinel (planned)
- Nessus Essentials / OpenVAS (planned)

## Virtual Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | DC01 |
| Workstation | CLIENT01 |
| Domain | homelab.local |
| Domain Controller IP | 192.168.56.10 |
| Workstation IP | 192.168.56.20 |
| Network | NAT + Host-Only |
| Server RAM | 8 GB |
| Server CPUs | 4 |
| Server Storage | 80 GB |

## Completed Infrastructure

- Installed Windows Server 2025.
- Installed and configured Active Directory Domain Services.
- Created the homelab.local domain.
- Configured DNS and verified domain name resolution.
- Created organizational units for IT, HR, Finance, Workstations, Servers, and Service Accounts.
- Created domain user accounts and security groups.
- Configured a Domain Security Baseline Group Policy.
- Exported and backed up the security baseline GPO.
- Installed Windows 11 CLIENT01.
- Joined CLIENT01 to the domain.
- Configured workstation and Domain Controller audit policies.
- Installed and verified Microsoft Sysmon.

## Project Status

### Lab 1: Active Directory Attack and Defense
**Status: Completed**

- [x] Windows Server 2025 configured
- [x] Active Directory domain created
- [x] Organizational units and user accounts created
- [x] Security groups configured
- [x] Domain Security Baseline GPO configured
- [x] Windows 11 workstation joined to the domain
- [x] Workstation and Domain Controller audit policies configured
- [x] Sysmon installed and verified
- [x] Failed login and account lockout simulations completed
- [x] Privilege escalation simulation completed
- [x] Security events investigated and documented

### Lab 2: SIEM and Threat Detection
**Status: Planned**

- Set up Microsoft Sentinel.
- Ingest Windows security logs.
- Create detection rules.
- Investigate suspicious login activity.
- Build dashboards and alerts.
- Write an incident report.

### Lab 3: Endpoint Detection and Response
**Status: Planned**

- Generate safe simulated malicious activity.
- Review endpoint telemetry.
- Investigate suspicious processes.
- Identify persistence attempts.
- Practice isolating a compromised endpoint.

### Lab 4: Vulnerability Management
**Status: Planned**

- Scan a deliberately vulnerable lab machine.
- Identify security weaknesses.
- Prioritize vulnerabilities by severity.
- Recommend remediation.
- Re-scan to verify fixes.

### Lab 5: Botnet Simulation and Detection
**Status: Planned**

- Build an isolated virtual lab environment.
- Simulate harmless bot and command-and-control behavior.
- Study command-and-control architecture.
- Analyze beaconing patterns and network traffic.
- Develop detection and threat-hunting techniques.
- Practice incident response and containment.

## Repository Structure

- `configuration/` — Exported configuration files and backups.
- `documentation/` — Technical documentation and lab reports.
- `screenshots/` — Screenshots documenting completed work.

## Skills Developing

- Windows Server Administration
- Active Directory Security
- Group Policy Management
- DNS and Networking
- PowerShell
- Windows Security Auditing
- Sysmon and Endpoint Monitoring
- SIEM and Threat Detection
- Incident Response
- Vulnerability Management
- Network Traffic Analysis
