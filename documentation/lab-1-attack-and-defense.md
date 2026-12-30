# Lab 1: Active Directory Attack and Defense

## Objective
Build an Active Directory environment, configure security auditing, simulate suspicious authentication activity, and investigate security events.

## Environment
- Domain Controller: DC01
- Workstation: CLIENT01
- Domain: homelab.local
- Test account: amorgan
- Operating system: Windows Server 2025 and Windows 11

## Security Configuration

### Domain Security Baseline
- Minimum password length: 14 characters
- Password complexity: Enabled
- Password history: 24 passwords
- Maximum password age: 90 days
- Account lockout threshold: 5 failed attempts
- Account lockout duration: 15 minutes

### Audit Policies
Configured workstation and domain controller audit policies for:
- Credential validation
- Kerberos authentication
- Successful and failed logons
- Account lockouts
- User account management
- Security group management
- Process creation

Process command-line auditing was also enabled through Group Policy.

### Sysmon
- Installed Sysmon on CLIENT01.
- Verified the Sysmon64 service was running.
- Confirmed the Sysmon Operational event channel was registered.
- Successfully retrieved Sysmon events using PowerShell.

## Attack Simulation 1: Failed Login Attempts

**Objective:** Generate and detect failed authentication attempts.

**Procedure:**
1. Attempted to authenticate as `HOMELAB\amorgan` using an incorrect password.
2. Opened Event Viewer on CLIENT01.
3. Filtered the Security log for Event ID 4625.

**Result:** Event ID 4625 was located, confirming that the failed login was recorded.

## Attack Simulation 2: Account Lockout

**Objective:** Demonstrate the domain account lockout policy.

**Procedure:**
1. Generated five failed login attempts against the test account.
2. Confirmed that `amorgan` became locked out.
3. Unlocked the account through Active Directory Users and Computers.
4. Changed the password when prompted at sign-in.

**Result:** Successfully signed in as `HOMELAB\amorgan` after account recovery.

## Next Steps
- Verify and document the Domain Controller lockout event (Event ID 4740).
- Simulate controlled privilege escalation.
- Investigate account and security group changes.
- Complete the incident investigation report.

## Privilege Escalation Simulation

A controlled local administrator privilege change was simulated on CLIENT01.

- Used the local LabAdmin account to add HOMELAB\amorgan to the local Administrators group.
- Verified the change using Windows Security Event ID 4732.
- Removed HOMELAB\amorgan from the local Administrators group.
- Verified the removal using Event ID 4733.

This demonstrated how an administrator can temporarily grant elevated workstation privileges and how Windows auditing records those changes.

The IT-Admins Active Directory group does not automatically grant Domain Admin privileges.

## Process Creation Auditing

Configured and verified process creation auditing on CLIENT01.

- Launched Notepad to generate a process creation event.
- Located Event ID 4688 in the Windows Security log.
- Verified that command-line information was included in the event.

## Sysmon Verification

Installed Sysmon on CLIENT01.

- Verified that the Sysmon64 service was running.
- Confirmed that the Microsoft-Windows-Sysmon/Operational log was collecting events.
- Retrieved recent Sysmon events using PowerShell.

## Account Lockout Verification

Simulated five failed login attempts against the test account.

- Located Event ID 4625 for failed logon activity.
- Located Event ID 4740 on the domain controller for the account lockout.
- Unlocked the account through Active Directory Users and Computers.
- Successfully signed in after account recovery.
