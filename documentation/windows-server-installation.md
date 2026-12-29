# Windows Server 2025 Installation

## Overview

This document outlines the installation process for Windows Server 2025 within Oracle VM VirtualBox.

The purpose of this installation is to establish a virtual server environment for learning Windows Server administration, Active Directory, networking, and cybersecurity fundamentals.

## Installation Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Virtualization Platform | Oracle VM VirtualBox |
| Host Operating System | Windows 11 |
| Virtual Machine Memory | 8 GB |
| Virtual Processors | 4 |
| Virtual Disk | 80 GB |
| Network Adapter | NAT |

## Installation Process

### 1. Windows Server 2025 ISO

The Windows Server 2025 installation ISO was downloaded from Microsoft's official website and used as the installation media for the virtual machine.

### 2. Virtual Machine Setup

A virtual machine was created in Oracle VM VirtualBox with the hardware specifications documented in [Virtual Machine Settings](virtual-machine-settings.md).

### 3. Operating System Installation

The Windows Server 2025 ISO was mounted to the virtual machine and used to begin the installation process.

### 4. Windows Server Setup

The installation process includes:

- Selecting the Windows Server edition.
- Accepting the Microsoft software license terms.
- Selecting the installation type.
- Selecting the virtual hard disk as the installation destination.
- Allowing Windows Server to complete installation.

### 5. Administrator Account

After installation, the built-in Administrator account is configured with a secure password.

The Administrator account will be used to perform initial server configuration and administrative tasks.

### 6. Initial Server Login

After completing installation, the virtual machine boots into Windows Server.

Server Manager provides the primary interface for managing server roles, features, and system configuration.

## Screenshots

Screenshots documenting the installation process will be added to the repository's `screenshots` directory.

Planned screenshots:

- [ ] Windows Server installation media
- [ ] Windows Server edition selection
- [ ] Installation progress
- [ ] Administrator account setup
- [ ] Initial Windows Server login
- [ ] Server Manager dashboard

## Installation Status

Installation documentation is in progress. Individual steps will be updated as the lab progresses.

## Next Steps

- Configure the server hostname.
- Configure a static IP address.
- Configure DNS settings.
- Install Active Directory Domain Services (AD DS).
- Promote the server to a domain controller.
- Create domain users and organizational units.

## Skills Developing

- Windows Server installation
- Virtualization
- Server administration
- Operating system configuration
- IT infrastructure management
