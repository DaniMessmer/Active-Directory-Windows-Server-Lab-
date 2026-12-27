# 08 – DNS and Group Policy Troubleshooting

## Overview

This stage of the lab focused on validating network connectivity between the Windows Server domain controller (DC01) and Windows 11 client (CLIENT01), investigating DNS registration, and configuring domain account lockout settings.

The lab uses the `adlab.test` Active Directory domain.

## 1. Network Configuration

The lab uses two network adapters on each virtual machine:

- **Adapter 1:** NAT connection for internet access.
- **Adapter 2:** Internal Network (`AD-LAB`) for communication between the domain controller and client.

The internal network configuration is:

| Machine | Internal IP | Subnet Mask | DNS |
|---|---|---|---|
| DC01 | 192.168.10.10 | 255.255.255.0 | 192.168.10.10 |
| CLIENT01 | 192.168.10.20 | 255.255.255.0 | 192.168.10.10 |

The client uses DC01 as its DNS server for Active Directory domain resolution.

## 2. DNS Troubleshooting

During testing, DNS resolution for the domain returned an unexpected NAT address (`10.0.2.15`) alongside the internal domain controller address.

Further investigation identified an unwanted DNS A record for DC01 pointing to the NAT interface address.

To prevent the NAT interface from registering itself in DNS, DNS registration was disabled on the relevant DC01 network adapter.

The incorrect A record was then removed from DNS Manager.

### Verification

The DNS cache was flushed on CLIENT01 and the following command was used:

```powershell
nslookup dc01.adlab.test 192.168.10.10
```

The lookup subsequently returned the expected internal address:

```text
192.168.10.10
```

This confirmed that the client could resolve the domain controller to its internal network address.

## 3. Network Connectivity and Domain Controller Discovery

Connectivity between CLIENT01 and DC01 was tested using:

```cmd
ping 192.168.10.10
```

The test completed successfully, with four packets received and no packet loss.

Domain controller discovery was also tested using:

```cmd
nltest /dsgetdc:adlab.test
```

The command was executed on CLIENT01 to check domain controller discovery.

Group Policy was subsequently refreshed using:

```cmd
gpupdate /force
```

## 4. Group Policy Investigation

The Default Domain Policy was inspected using Group Policy Management Console (GPMC).

The following configuration was verified:

- The Default Domain Policy was linked at the domain level.
- The link was enabled.
- Security filtering was set to Authenticated Users.
- No WMI filter was configured.
- The GPO status was Enabled.
- The policy was not Enforced.

The corresponding Group Policy folder was also checked in SYSVOL:

```text
C:\Windows\SYSVOL\sysvol\adlab.test\Policies\
{31B2F340-016D-11D2-945F-00C04FB984F9}
```

The folder contained `GPT.INI`, `Machine` and `User` directories.

The GPO was also queried using PowerShell:

```powershell
Get-GPO -Name "Default Domain Policy" |
Select-Object DisplayName, Id, GpoStatus
```

The policy was returned with the expected GUID and an enabled status.

### Outstanding issue

Despite these checks, the Default Domain Policy was not appearing in the expected Group Policy results report.

The report showed Local Group Policy as filtered out because it was empty, but did not provide confirmation that the Default Domain Policy had been applied.

This issue remains under investigation. Further checks are required to establish why the policy is not appearing in the results report.

## 5. Password and Account Lockout Policy

The Default Domain Policy was inspected to review domain password security settings.

The Account Lockout Policy was configured with the following values:

| Setting | Configured Value |
|---|---|
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

These settings are intended to reduce the risk of repeated password-guess
