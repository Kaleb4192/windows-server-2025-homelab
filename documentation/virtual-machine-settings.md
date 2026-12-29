# Virtual Machine Settings

## Overview

This document outlines the virtual machine configuration used to run Windows Server 2025 in Oracle VM VirtualBox.

The virtual machine was configured to provide sufficient resources for Windows Server administration, Active Directory, networking, and future cybersecurity lab exercises.

## Virtual Machine Specifications

| Component          | Configuration         |
| ------------------ | --------------------- |
| Operating System   | Windows Server 2025   |
| Hypervisor         | Oracle VM VirtualBox  |
| CPUs               | 4                     |
| RAM                | 8 GB                  |
| Virtual Hard Disk  | 80 GB                 |
| Disk Format        | VDI                   |
| Storage Allocation | Dynamically Allocated |
| Network Adapter    | NAT                   |
| EFI                | Disabled              |

## Hardware Configuration

### Processor

- Allocated 4 virtual CPUs.
- Provides processing resources for Windows Server operations and lab exercises.

### Memory

- Allocated 8 GB of RAM.
- Provides sufficient memory for basic server administration and Active Directory exercises.

### Storage

- Virtual disk capacity: 80 GB.
- Disk format: VDI (VirtualBox Disk Image).
- Storage type: Dynamically Allocated.
- The virtual disk expands as data is added rather than immediately consuming its full allocated capacity.

### Networking

- Network mode: NAT (Network Address Translation).
- Allows the virtual machine to access external networks through the host computer's network connection.

## Purpose

These settings establish the baseline virtual environment for the Windows Server 2025 homelab. Future configurations and exercises will build upon this virtual machine.
