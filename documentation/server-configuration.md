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
