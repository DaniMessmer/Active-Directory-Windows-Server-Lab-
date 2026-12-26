# 05 - DNS and Networking

## Overview

This document covers the network configuration of the Active Directory lab using Oracle VirtualBox.

The environment uses two network adapters per virtual machine to provide internet connectivity and communication between the domain controller and client workstation.

## Network Architecture

Both virtual machines use two network adapters:

### Adapter 1 - NAT

Configured to provide internet connectivity through VirtualBox NAT.

- Network mode: NAT
- IP assignment: DHCP
- Purpose: Internet access

### Adapter 2 - Internal Network

Configured to allow communication between virtual machines.

- Network mode: Internal Network
- Network name: AD-LAB
- Subnet: 192.168.10.0/24
- Purpose: Internal Active Directory communication

## IP Address Configuration

### Domain Controller - DC01

| Setting | Configuration |
|---|---|
| Internal IP address | 192.168.10.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | Not configured |
| Preferred DNS | 192.168.10.10 |

### Client Workstation - CLIENT01

| Setting | Configuration |
|---|---|
| Internal IP address | 192.168.10.20 |
| Subnet mask | 255.255.255.0 |
| Default gateway | Not configured |
| Preferred DNS | 192.168.10.10 |

The NAT adapters remained configured for automatic IP and DNS assignment.

## DNS Configuration

Windows Server DNS was installed as part of the Active Directory Domain Services deployment.

DC01 hosts DNS services for the adlab.test domain.

CLIENT01 uses 192.168.10.10 as its preferred DNS server.

This allows the workstation to resolve the domain and locate Active Directory services.

## Connectivity Testing

Used Command Prompt on CLIENT01 to test communication with the domain controller.

### Ping Test

Command:

ping 192.168.10.10

The test successfully received replies from DC01 when the domain controller was running.

### DNS Lookup Test

Command:

nslookup adlab.test 192.168.10.10

The test successfully resolved the domain using the DNS server hosted on DC01.

## Troubleshooting Exercises

### Initial Connectivity Failure

CLIENT01 initially returned request timed out when attempting to ping DC01.

Investigation established that the DC01 virtual machine was powered off.

After starting DC01, connectivity testing was successful.

### Incorrect Network Adapter Configuration

During initial IP configuration, Windows reported that 192.168.10.20 was already assigned to another network adapter.

Used ipconfig /all to identify the adapter configuration.

The NAT adapter was restored to automatic IP and DNS assignment, and the static IP configuration was applied to the internal AD-LAB adapter.

### Commands Practised

| Command | Purpose |
|---|---|
| ipconfig /all | Displays detailed network configuration |
| ping | Tests network connectivity |
| nslookup | Tests DNS name resolution |

## Outcome

Successfully configured communication between DC01 and CLIENT01 using a VirtualBox internal network.

Verified connectivity and DNS resolution between the Windows 11 workstation and the Active Directory domain controller.

The environment was ready for domain joining and Group Policy exercises.

