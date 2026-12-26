# 06 - Domain Joining Windows 11

## Overview

This document covers the installation and configuration of a Windows 11 Enterprise client workstation and its integration into the Active Directory domain.

The objective was to connect a Windows workstation to the domain controller and verify centralised authentication using a domain user account.

## Client Workstation Configuration

| Setting | Configuration |
|---|---|
| Computer Name | CLIENT01 |
| Operating System | Windows 11 Enterprise Evaluation |
| Virtualisation Platform | Oracle VirtualBox |
| Memory | 8 GB |
| Processors | 2 |
| Virtual Hard Disk | 100 GB |
| Domain | adlab.test |

## Network Configuration

CLIENT01 was configured with two network adapters:

- Adapter 1: NAT for internet connectivity.
- Adapter 2: Internal Network named AD-LAB.

The internal network adapter was configured with:

| Setting | Configuration |
|---|---|
| IP Address | 192.168.10.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Not configured |
| Preferred DNS | 192.168.10.10 |

The preferred DNS address points to DC01, allowing the workstation to locate Active Directory services.

## Domain Controller Connectivity

Before joining the domain, connectivity between CLIENT01 and DC01 was tested.

The following commands were used:

### Ping Test

ping 192.168.10.10

Confirmed network connectivity to the domain controller.

### DNS Lookup

nslookup adlab.test 192.168.10.10

Confirmed that the domain could be resolved using the DNS server hosted on DC01.

## Joining the Active Directory Domain

The workstation was joined to the adlab.test domain.

Steps performed:

1. Opened System Properties using sysdm.cpl.
2. Selected the Computer Name tab.
3. Selected Change.
4. Confirmed the computer name was CLIENT01.
5. Selected Domain and entered adlab.test.
6. Supplied ADLAB\Administrator credentials.
7. Received confirmation that the workstation had successfully joined the domain.
8. Restarted CLIENT01.

## Domain User Authentication

After restarting, the workstation was tested using a domain user account.

Test account:

| Setting | Configuration |
|---|---|
| User | Alex Morgan |
| Username | alex.morgan |
| Domain | ADLAB |
| Security Group | IT-Support |

The user initially could not authenticate because the temporary password had been forgotten.

The password was reset through Active Directory Users and Computers on DC01.

CLIENT01 was then used to authenticate with:

ADLAB\alex.morgan

The user successfully logged in and completed the required password change.

## Skills Practised

- Windows 11 virtual machine deployment.
- IPv4 network configuration.
- DNS configuration.
- Network connectivity testing.
- Windows domain joining.
- Domain administrator authentication.
- Domain user authentication.
- Active Directory password resets.
- Troubleshooting login issues.

## Outcome

Successfully joined a Windows 11 Enterprise workstation to the adlab.test Active Directory domain.

Verified that a centrally managed domain user could successfully authenticate on the workstation.

