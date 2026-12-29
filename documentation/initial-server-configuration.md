# Initial Server Configuration

## Overview

This document records the post-installation configuration of the Windows Server 2025 virtual machine.

The objective is to prepare the server for network communication, centralized administration, and future Active Directory deployment.

## 1. Server Identification

The server hostname will be configured to provide a recognizable identity within the lab environment.

| Setting | Value |
|---|---|
| Server Name | SERVER2025 |
| Operating System | Windows Server 2025 |
| Environment | Oracle VM VirtualBox |
| Role | Standalone Server (Initial Setup) |

## 2. Network Configuration

The server's network configuration will be reviewed before deploying additional server roles.

Configuration details:

- Network adapter: VirtualBox NAT
- IP addressing: DHCP initially
- DNS: Reviewed and verified
- Default gateway: Verified through network configuration

A static IP address will be configured when preparing the server for Active Directory Domain Services.

## 3. System Administration

Initial administrative tasks:

- Review Server Manager.
- Verify operating system information.
- Check system activation status.
- Review installed Windows features.
- Check available Windows updates.

## 4. Security Baseline

Initial security considerations:

- Use a strong Administrator password.
- Review Windows Defender Firewall.
- Verify Microsoft Defender protection.
- Install applicable security updates.
- Avoid unnecessary administrative accounts.
- Review available Windows security settings.

## 5. Configuration Progress

- [ ] Rename server.
- [ ] Verify network connectivity.
- [ ] Review IP configuration.
- [ ] Verify DNS settings.
- [ ] Check Windows updates.
- [ ] Review firewall configuration.
- [ ] Verify Microsoft Defender status.

## 6. Screenshots

Screenshots will be added as configuration tasks are completed.

Planned evidence:

- Server hostname
- IP configuration (`ipconfig /all`)
- Network adapter settings
- Windows Defender Firewall
- Server Manager dashboard

## 7. Next Steps

- Configure a permanent static IP address.
- Install Active Directory Domain Services.
- Configure DNS.
- Promote the server to a domain controller.
- Create a Windows domain environment
