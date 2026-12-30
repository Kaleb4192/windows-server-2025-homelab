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
