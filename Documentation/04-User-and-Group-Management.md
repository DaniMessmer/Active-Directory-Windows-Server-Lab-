# 04 - User and Group Management

## Overview

This document covers user and security group administration within the Active Directory domain.

The objective was to practise common IT support and systems administration tasks, including account creation, group membership management, password resets and account activation.

## Organisational Unit Structure

Created the following structure within the adlab.test domain:

Company
- Users
- Computers
- Groups
- Service Accounts

These organisational units provide a logical structure for managing domain objects.

## User Account Creation

Created a test domain user account using Active Directory Users and Computers.

| Setting | Configuration |
|---|---|
| First Name | Alex |
| Last Name | Morgan |
| Username | alex.morgan |
| Domain | adlab.test |
| Account Location | Company/Users |

The account was configured to require a password change at the next logon.

## Security Group Creation

Created a Global Security Group to represent the IT support department.

| Setting | Configuration |
|---|---|
| Group Name | IT-Support |
| Group Scope | Global |
| Group Type | Security |
| Location | Company/Groups |

Added Alex Morgan to the IT-Support security group.

Group-based administration allows permissions to be assigned to groups rather than individually configuring each user account.

## Password Reset Exercise

Practised a password reset using Active Directory Users and Computers.

Steps performed:

1. Located the Alex Morgan account.
2. Right-clicked the account and selected Reset Password.
3. Assigned a new temporary password.
4. Enabled the requirement to change the password at the next logon.
5. Confirmed the password reset.

This simulated a common first-line IT support request involving a user who has forgotten their password.

## Account Management

Practised disabling and re-enabling a domain user account.

- Disabled the Alex Morgan account.
- Verified the account was disabled.
- Re-enabled the account.

These actions demonstrate basic account lifecycle administration and access control.

## Domain Authentication Testing

Logged into CLIENT01 using the domain account:

ADLAB\alex.morgan

The initial password was reset after it was forgotten.

The user successfully authenticated against the Active Directory domain and completed the password change at first logon.

## Skills Practised

- Active Directory Users and Computers.
- Organisational Unit management.
- Domain user provisioning.
- Security group creation.
- Group membership management.
- Password resets.
- Account enabling and disabling.
- Domain user authentication.

## Outcome

Successfully created and managed a domain user and security group.

Tested password resets, account status changes and authentication from a separate Windows 11 domain-joined workstation.

