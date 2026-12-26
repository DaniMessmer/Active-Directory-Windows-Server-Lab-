
# 01 - Lab Architecture

## Overview

This document describes the architecture of my virtualised Active Directory lab.

The environment consists of a Windows Server 2025 domain controller and a Windows 11 Enterprise workstation, running as virtual machines using Oracle VirtualBox.

The purpose of this project is to develop practical skills in IT support, systems administration, networking and Windows infrastructure.

## Infrastructure

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Enterprise Evaluation |
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Domain Name | adlab.test |
| NetBIOS Domain | ADLAB |
| Directory Services | Active Directory |
| DNS | Windows Server DNS |

## Network Architecture

The virtual machines use two network adapters:

- Adapter 1: NAT for internet connectivity.
- Adapter 2: Internal Network named AD-LAB for communication between virtual machines.

### IP Address Configuration

| Device | Adapter | IP Address |
|---|---|---|
| DC01 | NAT | DHCP |
| DC01 | AD-LAB | 192.168.10.10 |
| CLIENT01 | NAT | DHCP |
| CLIENT01 | AD-LAB | 192.168.10.20 |

Subnet mask: 255.255.255.0

The internal network uses DC01 as its DNS server.

### DNS Configuration

CLIENT01 uses 192.168.10.10 as its preferred DNS server.

DC01 hosts the DNS services required for Active Directory domain resolution.

## Active Directory Structure

Domain: adlab.test

Organisational Units:

- Company
  - Users
  - Computers
  - Groups
  - Service Accounts

Security Groups:

- IT-Support

Test User:

- Alex Morgan

## Project Objectives

- Deploy a Windows Server domain controller.
- Configure Active Directory Domain Services.
- Configure DNS.
- Create and manage domain user accounts.
- Configure organisational units and security groups.
- Join a Windows 11 workstation to the domain.
- Configure and troubleshoot Group Policy.
- Develop practical Windows administration and IT support skills.
