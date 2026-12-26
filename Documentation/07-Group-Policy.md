# 07 - Group Policy Configuration

## Overview

This document covers the initial configuration of Group Policy within the Active Directory domain.

The objective was to configure domain password requirements and practise Group Policy administration and verification.

## Group Policy Management

Opened Group Policy Management on DC01 through Server Manager.

Navigated to:

Forest: adlab.test
Domains: adlab.test

Located and edited the Default Domain Policy.

## Password Policy Configuration

Navigated through the Group Policy Management Editor:

Computer Configuration
- Policies
  - Windows Settings
    - Security Settings
      - Account Policies
        - Password Policy

Configured the following settings:

| Policy | Configuration |
|---|---|
| Enforce password history | 5 passwords |
| Maximum password age | 0 days (passwords do not expire) |
| Minimum password age | 1 day |
| Minimum password length | 12 characters |
| Password complexity | Enabled |
| Store passwords using reversible encryption | Disabled |

## Applying Group Policy

Used the following command on DC01:

gpupdate /force

This forces a Group Policy refresh.

## Verifying Domain Password Settings

Used the following command:

net accounts /domain

The returned values matched the configured domain password policy:

- Minimum password length: 12 characters
- Password history: 5 passwords
- Minimum password age: 1 day
- Maximum password age: Unlimited

## Group Policy Troubleshooting

Used the following command on CLIENT01:

gpresult /r /scope computer

The Default Domain Policy did not appear under the applied Group Policy Objects.

Although net accounts /domain returned the expected domain password settings, further investigation is required to understand why the policy was not listed in the Group Policy results.

This remains an outstanding troubleshooting exercise.

## Skills Practised

- Navigating Group Policy Management.
- Editing domain Group Policy Objects.
- Configuring password policies.
- Using gpupdate /force.
- Verifying domain password settings.
- Using gpresult to investigate applied policies.
- Troubleshooting Group Policy reporting.

## Outcome

Successfully configured the domain password policy and verified the reported settings using net accounts /domain.

Further investigation is required to establish why Default Domain Policy was not appearing in the CLIENT01 Group Policy results.

