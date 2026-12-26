# 02 - Windows Server Installation

## Overview

This document covers the creation and installation of a Windows Server 2025 virtual machine using Oracle VirtualBox.

The server acts as the domain controller for the Active Directory lab.

## Virtual Machine Configuration

| Setting | Configuration |
|---|---|
| Virtual Machine Name | Windows Server 2025 - DC01 |
| Operating System | Windows Server 2025 |
| Edition | Standard Evaluation |
| Installation Type | Desktop Experience |
| Initial Memory | 4 GB |
| Updated Memory | 8 GB |
| CPU Allocation | 2 processors |
| Virtual Hard Disk | 80 GB |
| Disk Format | VDI |
| Disk Allocation | Dynamically allocated |
| Virtualisation Platform | Oracle VirtualBox |

## Installation Process

1. Created a new virtual machine in Oracle VirtualBox.
2. Mounted the Windows Server 2025 Evaluation ISO.
3. Selected Windows Server 2025 Standard Evaluation with Desktop Experience.
4. Selected Custom installation.
5. Installed Windows Server onto the 80 GB virtual disk.
6. Configured the local Administrator password.
7. Completed the initial Windows Server setup.

## Initial Server Configuration

Following installation:

- Logged into Windows Server.
- Opened Server Manager.
- Skipped the optional Azure Arc setup.
- Renamed the computer to DC01.
- Restarted the virtual machine to apply the computer name change.

## Virtual Machine Performance

During Active Directory Domain Services installation, the virtual machine became unresponsive.

The initial allocation of 4 GB RAM was increased to 8 GB, while retaining 2 processors.

The virtual machine subsequently restarted successfully, and the Active Directory installation was confirmed.

## Outcome

Windows Server 2025 was successfully installed and configured.

The machine was prepared for the installation of Active Directory Domain Services and promotion to a domain controller.

