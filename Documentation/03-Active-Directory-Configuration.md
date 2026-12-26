# 03 - Active Directory Configuration

## Overview

This document covers the installation and configuration of Active Directory Domain Services (AD DS) on Windows Server 2025.

The objective was to establish a domain environment for centralised user authentication, computer management and administration.

## Domain Controller Configuration

| Setting | Configuration |
|---|---|
| Server Name | DC01 |
| Operating System | Windows Server 2025 Standard Evaluation |
| Domain Name | adlab.test |
| NetBIOS Name | ADLAB |
| Domain Controller | DC01 |
| Directory Services | Active Directory Domain Services |
| DNS Server | DC01 |

## Installing Active Directory Domain Services

The AD DS role was installed through Server Manager.

Installation process:

1. Opened Server Manager.
2. Selected Manage → Add Roles and Features.
3. Selected Role-based or feature-based installation.
4. Selected DC01 as the destination server.
5. Selected Active Directory Domain Services.
6. Added the required management features.
7. Completed the role installation.

## Promoting the Server to a Domain Controller

Following the AD DS role installation:

1. Selected the Server Manager notification flag.
2. Chose Promote this server to a domain controller.
3. Selected Add a new forest.
4. Entered adlab.test as the root domain name.
5. Enabled DNS Server and Global Catalog.
6. Configured a Directory Services Restore Mode (DSRM) password.
7. Accepted the default database, log and SYSVOL paths.
8. Completed the prerequisite checks.
9. Installed and promoted the server to a domain controller.

The server restarted automatically after promotion.

## DNS Configuration

DNS was installed alongside Active Directory Domain Services.

The domain controller uses DNS to provide name resolution and support Active Directory services.

The internal network interface on DC01 was configured with:

- IP address: 192.168.10.10
- Subnet mask: 255.255.255.0
- Preferred DNS: 192.168.10.10
- Default gateway: Not configured on the internal adapter.

## Domain Verification

After restarting:

- Logged into the domain using ADLAB\Administrator.
- Opened Server Manager.
- Accessed Active Directory Users and Computers.
- Confirmed that the adlab.test domain was available.
- Confirmed that Active Directory management tools were accessible.

## Outcome

DC01 was successfully promoted to a domain controller.

The adlab.test domain was established, with Active Directory and DNS services operational.

The environment was ready for organisational unit creation, user administration and domain workstation configuration.

