# Windows Server 2025 Configuration

## Overview

This document covers the installation and initial configuration of Windows Server 2025 for the Active Directory Attack & Defense homelab.

## Server Information

| Setting | Configuration |
|---|---|
| Operating System | Windows Server 2025 Standard Evaluation |
| Server Name | DC01 |
| Domain Name | homelab.local |
| NetBIOS Name | HOMELAB |
| Server Role | Domain Controller |
| Virtualization | Oracle VirtualBox |

## Network Configuration

The virtual machine uses two network adapters to separate internet connectivity from private lab traffic.

| Adapter | Network Type | IPv4 Address | Purpose |
|---|---|---|---|
| Ethernet | NAT | 10.0.2.15 | Internet connectivity |
| Ethernet 2 | Host-Only | 192.168.56.10 | Private lab communication |

### Static IP Configuration

The Host-Only adapter was configured with the following IPv4 settings:

- IP Address: `192.168.56.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: Not configured
- Preferred DNS Server: `127.0.0.1`

The NAT adapter remains configured to obtain its IP address automatically.

## Active Directory Installation

The Active Directory Domain Services (AD DS) server role was installed through Server Manager using the Add Roles and Features Wizard.

The server was subsequently promoted to a Domain Controller.

### Domain Configuration

A new Active Directory forest was created with the following settings:

- Root Domain: `homelab.local`
- NetBIOS Domain Name: `HOMELAB`
- DNS Server: Enabled
- Global Catalog: Enabled
- Read-Only Domain Controller: Disabled

The DNS delegation warning was expected because this was a new forest without an existing parent DNS zone.

The prerequisite check completed without critical errors.

## DNS Configuration

The DNS Server role was installed and configured during Domain Controller promotion.

DNS is required for Active Directory domain name resolution and domain services.

## Verification

Following Domain Controller promotion, the server restarted successfully.

After logging back in, Server Manager displayed both:

- Active Directory Domain Services (AD DS)
- DNS

This confirmed that the server roles were recognized after promotion.

## Evidence

Screenshots documenting the completed configuration are available in the `screenshots/` directory:

- `server-manager-ad-ds.png`
- `dns-overview.png`

## Project Status

**Completed:** Initial Windows Server configuration, network setup, Active Directory installation, and Domain Controller promotion.

**Next:** Verify Active Directory and DNS functionality before configuring domain users, organizational units, and Group Policy.








## DNS Configuration and Verification

### DNS Configuration
- Configured the Windows Server 2025 domain controller (DC01) as the DNS server for the `homelab.local` domain.
- Configured the Host-Only network adapter with the static IP address `192.168.56.10`.
- Set the Host-Only adapter's preferred DNS server to `127.0.0.1`.
- Kept the NAT adapter enabled for internet connectivity.
- Disabled DNS registration on the NAT adapter to prevent its address from being registered in the domain DNS zone.

### DNS Record Troubleshooting
- Identified incorrect DNS A records registering the NAT address `10.0.2.15`.
- Removed the incorrect records for the domain root and `dc01`.
- Preserved the correct Host-Only address records.

### DNS Verification
- Ran `nslookup homelab.local` from the domain controller.
- Confirmed that the domain resolved successfully to `192.168.56.10`.
- Verified that the incorrect NAT address `10.0.2.15` was no longer returned.

### Screenshot Evidence
- `screenshots/dns-resolution-test.png` — Successful DNS resolution of `homelab.local` to the domain controller's Host-Only IP address.







## Active Directory Organizational Units

Created and verified the following Organizational Unit (OU) structure in the `homelab.local` domain.

### Domain Structure

- **User Accounts**
  - IT
  - HR
  - Finance
- **Workstations**
- **Servers**
- **Service Accounts**

### Configuration Notes

- Enabled accidental-deletion protection on the custom OUs.
- Retained the default Windows `Users` and `Computers` containers.
- Created separate OUs to organize domain users, workstations, servers, and service accounts.







## Active Directory Users and Security Groups

### Domain User Accounts

Created the following domain user accounts:

| Department | Name | Username |
|---|---|---|
| IT | Alex Morgan | `amorgan` |
| HR | Jamie Taylor | `jtaylor` |
| Finance | Chris Reed | `creed` |
| Service Accounts | svc-backup | `svc-backup` |

### Security Groups

Created the following Global Security groups:

| Group | Department | Member |
|---|---|---|
| IT-Admins | IT | `amorgan` |
| HR-Users | HR | `jtaylor` |
| Finance-Users | Finance | `creed` |

### Configuration Notes

- Created separate user accounts for each department.
- Created a dedicated service account named `svc-backup`.
- Created Global Security groups for department-based access management.
- Added each department user to the corresponding security group.
- `IT-Admins` membership does not grant Domain Administrator privileges.

### Screenshot Evidence

- `screenshots/ad-it-users-groups.png`
- `screenshots/ad-hr-users-groups.png`
- `screenshots/ad-finance-users-groups.png`
- `screenshots/ad-service-account.png`





## Group Policy Security Baseline

Created and linked a Group Policy Object (GPO) named `Domain Security Baseline` to the `homelab.local` domain.

### Password Policy

| Setting | Configured Value |
|---|---|
| Enforce password history | 24 passwords |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Minimum password length | 14 characters |
| Password complexity | Enabled |
| Reversible password encryption | Disabled |

### Account Lockout Policy

| Setting | Configured Value |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

### Verification

- Confirmed the GPO was linked to the domain.
- Confirmed the GPO appeared under Applied Group Policy Objects in `gpresult /r`.
- Ran `gpupdate /force`.
- Verified the effective domain password policy using `Get-ADDefaultDomainPasswordPolicy`.
- Exported the GPO backup.

### Backup

The exported GPO backup is stored in:

`configuration/Domain-Security-Baseline-Backup.zip`






## Windows 11 Domain-Joined Workstation

Created a Windows 11 Pro virtual machine named `CLIENT01` using Oracle VirtualBox.

### Network Configuration

| Adapter | Configuration |
|---|---|
| Adapter 1 | NAT |
| Adapter 2 | Host-Only |
| Static IP | 192.168.56.20 |
| DNS Server | 192.168.56.10 |

### Domain Integration

- Joined `CLIENT01` to `homelab.local`.
- Authenticated using the domain Administrator account.
- Moved the computer object into the `Workstations` OU.
- Verified connectivity to DC01 using `ping`.
- Verified DNS resolution using `nslookup homelab.local`.
- Ran `gpupdate /force`.
- Confirmed `Domain Security Baseline` appeared under Applied Group Policy Objects using `gpresult /r`.

## Advanced Audit Policies

Created and linked two Group Policy Objects to enable security auditing.

### Workstation Audit Policy

Linked to the Workstations OU.

Configured:
- Audit Credential Validation: Success and Failure
- Audit Logon: Success and Failure
- Audit Account Lockout: Success
- Audit Special Logon: Success
- Audit User Account Management: Success and Failure
- Audit Security Group Management: Success and Failure
- Audit Process Creation: Success

Enabled command-line inclusion in process creation events.

### Domain Controller Audit Policy

Linked to the Domain Controllers OU.

Configured:
- Audit Credential Validation: Success and Failure
- Audit Kerberos Authentication Service: Success and Failure
- Audit Kerberos Service Ticket Operations: Success and Failure
- Audit User Account Management: Success and Failure
- Audit Security Group Management: Success and Failure
- Audit Logon: Success and Failure
- Audit Account Lockout: Success
- Audit Special Logon: Success
- Audit Process Creation: Success

Enabled command-line inclusion in process creation events.

## Sysmon Installation

Installed Microsoft Sysmon on CLIENT01 using the official Microsoft Sysinternals download.

Verification:
- Confirmed Sysmon64 service was running.
- Confirmed Microsoft-Windows-Sysmon/Operational event log was collecting events.
- Retrieved recent Sysmon events using PowerShell.

Sysmon is currently running with its default configuration.
