# Microsoft Intune Device Compliance and Remediation

## Project Overview

This project documents a recreated Intune compliance incident involving Windows devices reporting as noncompliant after an operating system update.

## Business Problem

Several managed devices appeared as noncompliant. This affected access to Microsoft 365 services protected by Conditional Access.

## Tools Used

Microsoft Intune

Microsoft Entra ID

Windows 11

BitLocker

Microsoft Defender Antivirus

Company Portal

## Investigation

1. Reviewed the device compliance status.

2. Checked the failed compliance controls.

3. Reviewed the last device check in time.

4. Checked BitLocker, Secure Boot, antivirus, and firewall status.

5. Triggered an Intune synchronisation.

6. Restarted the Intune Management Extension.

7. Validated the device status after remediation.

## Outcome

The affected devices returned to a compliant state after policy synchronisation and local remediation.

## Skills Demonstrated

Endpoint management

Compliance troubleshooting

Conditional Access awareness

Security control validation

Technical documentation

User communication
