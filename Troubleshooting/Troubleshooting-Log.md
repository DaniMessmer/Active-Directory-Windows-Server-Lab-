# Troubleshooting Log

## Overview

This document records troubleshooting exercises encountered while building and configuring the Active Directory lab.

The objective is to demonstrate a structured approach to identifying problems, investigating potential causes, implementing solutions and verifying results.

---

## Issue 1 - Windows Server Virtual Machine Became Unresponsive

### Symptoms
The Windows Server 2025 virtual machine became unresponsive during the installation of Active Directory Domain Services.

Mouse and keyboard input stopped working inside the virtual machine.

### Investigation
- Confirmed that the host Windows 11 computer was still responsive.
- Identified that the issue was isolated to the virtual machine.
- Checked the virtual machine resource allocation.

### Resolution
- Powered off the unresponsive virtual machine.
- Increased allocated memory from 4 GB to 8 GB.
- Retained 2 virtual processors.
- Restarted the virtual machine.

### Verification
Windows Server restarted successfully.
Active Directory Domain Services was confirmed as installed.

### Learning Outcome
Developed experience investigating virtual machine performance and resource allocation issues.

---

## Issue 2 - IP Address Conflict Between Network Adapters

### Symptoms
Windows reported that 192.168.10.20 was already assigned to another network adapter.

### Investigation
Used:

ipconfig /all

Identified that the NAT adapter had been incorrectly configured with the static IP address, while the internal network adapter had an automatic private IP address beginning with 169.254.

### Resolution
- Restored the NAT adapter to automatic IP and DNS assignment.
- Configured the static IP address on the correct internal AD-LAB adapter.
- Configured the preferred DNS server to point to DC01.

### Final Configuration
- CLIENT01 internal IP: 192.168.10.20
- Subnet mask: 255.255.255.0
- Preferred DNS: 192.168.10.10

### Verification
Successfully established connectivity between CLIENT01 and DC01.

### Learning Outcome
Developed experience identifying network adapter configuration errors and understanding the difference between NAT and internal networking.

---

## Issue 3 - Client Could Not Initially Reach Domain Controller

### Symptoms
CLIENT01 initially returned request timed out when attempting to ping 192.168.10.10.

### Investigation
Checked the state of both virtual machines.

Identified that DC01 was powered off.

### Resolution
Started the DC01 virtual machine and allowed Windows Server to initialise.

### Verification
Repeated the connectivity tests.

- Ping to 192.168.10.10 succeeded.
- DNS lookup for adlab.test succeeded.

### Learning Outcome
Learned the importance of checking device availability before investigating more complex network faults.

---

## Issue 4 - Forgotten Domain User Password

### Symptoms
The test domain user Alex Morgan could not log in to CLIENT01 because the temporary password had been forgotten.

### Investigation
Accessed Active Directory Users and Computers on DC01.

Located the Alex Morgan account.

### Resolution
- Reset the user's password.
- Enabled the requirement to change the password at next logon.
- Returned to CLIENT01.
- Logged in using the new temporary password.

### Verification
Alex Morgan successfully authenticated against the Active Directory domain and completed the password change.

### Learning Outcome
Practised a common first-line IT support task involving password resets and domain authentication.

---

## Issue 5 - Default Domain Policy Missing From GPResult

### Symptoms
The Default Domain Policy did not appear under Applied Group Policy Objects when running:

gpresult /r /scope computer

on CLIENT01.

### Investigation
- Confirmed that the password policy had been configured in Default Domain Policy on DC01.
- Ran gpupdate /force on DC01.
- Ran net accounts /domain on DC01.
- Confirmed that the returned password policy values matched the configured settings.
- Repeated the domain password policy check from CLIENT01.

### Current Status
The domain password settings are being reported correctly by net accounts /domain.

However, Default Domain Policy does not appear in the CLIENT01 computer-scope Group Policy results.

Further investigation is required.

### Next Steps
- Check whether the Group Policy Object is being filtered out.
- Review Group Policy inheritance and permissions.
- Verify computer policy processing on CLIENT01.
- Generate and inspect a detailed Group Policy report.

### Learning Outcome
Developed experience using Group Policy diagnostic commands and identifying discrepancies between domain account policy settings and client Group Policy reporting.

---

## Troubleshooting Commands Practised

| Command | Purpose |
|---|---|
| ipconfig /all | Inspect network adapter configuration |
| ping | Test network connectivity |
| nslookup | Test DNS resolution |
| net accounts /domain | Inspect domain password policy |
| gpupdate /force | Force Group Policy refresh |
| gpresult /r | Display applied Group Policy information |
| gpresult /r /scope computer | Display computer-scope Group Policy information |

---

## Overall Learning Outcomes

The troubleshooting exercises provided practical experience in:

- Virtual machine troubleshooting.
- Windows Server administration.
- IPv4 configuration.
- Network adapter troubleshooting.
- DNS resolution.
- Active Directory account administration.
- Password resets.
- Group Policy troubleshooting.
- Command-line diagnostics.

This log will continue to be updated as additional troubleshooting exercises are completed.

