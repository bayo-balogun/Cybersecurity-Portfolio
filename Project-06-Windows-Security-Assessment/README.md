# Project 06 — Windows Security Assessment

**Assessment Area:** Windows Endpoint Security
**Platform:** Windows 11 Pro 23H2 (64-bit)
**Build:** 22631.6199
**Assessment Date:** 17 December 2026
**Assessment Type:** Defensive Security Assessment and Hardening
**Environment:** Isolated VMware Fusion Training Lab
**Status:** Assessment completed; selected remediations verified

---

## 1. Project Overview

This project documents a hands-on security assessment of a dedicated Windows 11 Pro training virtual machine.

The assessment examined endpoint security configuration, local accounts and password policy, Windows Defender, Windows Defender Firewall, NTFS permissions, Windows services, and Internet Information Services (IIS), including its FTP configuration.

The objective was to identify security weaknesses, distinguish confirmed misconfigurations from unproven security impacts, apply carefully selected remediations, and verify the resulting security posture.

The assessment followed a controlled approach designed to preserve the training environment and avoid disrupting other laboratory systems.

## 2. Objectives

- Assess local account configuration and administrative privileges.
- Review password and account-lockout policies.
- Examine NTFS permissions and application-directory security.
- Inspect Windows services and service executable permissions.
- Review Microsoft Defender protection settings.
- Assess Windows Defender Firewall configuration and inbound exposure.
- Inspect IIS website and FTP configuration.
- Identify unsupported operating-system versions and lifecycle risks.
- Apply authorized, reversible security improvements.
- Validate remediation through post-change checks.

## 3. Scope

### In scope

- Windows 11 Pro training virtual machine.
- Local users and groups.
- Local security policy and password policy.
- NTFS access-control lists (ACLs).
- Windows services and service permissions.
- Microsoft Defender Antivirus.
- Windows Defender Firewall.
- IIS website configuration.
- FTP authentication, authorization, TLS and directory permissions.
- Post-remediation configuration verification.

### Out of scope

- The separate personal Windows virtual machine.
- Windows Server 2019 and Windows Server 2022.
- Active Directory infrastructure and domain-controller configuration.
- Production systems or networks.
- Exploitation of identified weaknesses.
- Credential attacks or unauthorized access attempts.
- Destructive testing and persistence techniques.

## 4. Methodology

The assessment used a structured process:

1. **Establish scope:** Confirm the target system and boundaries of authorized testing.
2. **Establish recovery:** Create a VMware snapshot before remediation.
3. **Identify:** Collect operating-system, account, network and service information.
4. **Inspect:** Examine security policies, ACLs, firewall rules, Defender settings and IIS configuration.
5. **Evaluate:** Determine whether each observation was confirmed, unresolved or potentially exploitable.
6. **Remediate:** Apply selected security changes with consideration for training-lab requirements.
7. **Verify:** Recheck effective configuration and relevant network connectivity.
8. **Document:** Record findings, actions, limitations and residual risks.

## 5. Tools and Technologies

| Tool / Technology | Assessment Use |
|---|---|
| Windows PowerShell | Configuration inspection and security verification |
| Get-LocalUser | Local account enumeration |
| Get-LocalGroupMember | Local group membership review |
| Get-NetFirewallProfile | Firewall profile inspection |
| Get-NetFirewallRule | Firewall rule analysis |
| Get-MpComputerStatus | Microsoft Defender status verification |
| Get-MpPreference | Defender policy inspection |
| icacls | NTFS permission assessment |
| Get-CimInstance | Operating-system and service information |
| Get-Service | Service inventory |
| sc.exe | Windows service configuration inspection |
| secedit | Local security policy review |
| gpresult | Group Policy resultant configuration |
| IIS PowerShell tools | Website and binding inspection |
| VMware Fusion | Virtual-machine isolation and snapshot recovery |

## 6. Findings Register

The assessment identified 14 findings or security observations. Their status and evidential limitations are summarized below.

| ID | Finding | Assessment Status |
|---|---|---|
| WSA-01 | Three members of the local Administrators group | Verified |
| WSA-02 | Enabled administrator account configured not to require a password | Verified configuration; blank password not established |
| WSA-03 | Enabled standard accounts configured not to require a password | Verified configuration; blank passwords not established |
| WSA-04 | Minimum password length set to zero | Confirmed weakness |
| WSA-05 | Password complexity disabled | Confirmed weakness |
| WSA-06 | Password history disabled | Confirmed weakness |
| WSA-07 | SMB account password expiration date had passed | Verified; operational impact unresolved |
| WSA-08 | Windows 11 Pro 23H2 operating-system lifecycle risk | Confirmed |
| WSA-09 | OBS Vulkan components writable by standard Users and globally registered | Confirmed misconfiguration; exploitation not established |
| WSA-10 | Application directories inherit certain user child-creation permissions | Verified; security impact not established |
| WSA-11 | Broad FTP authorization and directory permissions; TLS optional | Confirmed misconfiguration; remediation deferred |
| WSA-12 | Windows Defender Firewall profiles disabled | Remediated and verified |
| WSA-13 | Broad inbound HTTP firewall allowance | Remediated and verified |
| WSA-14 | Microsoft Defender protections disabled through Local Group Policy | Remediated and verified |

**Important:** These observations are not all confirmed vulnerabilities. Configuration weaknesses, unresolved risks and demonstrated exploitability are different evidential categories. No successful privilege escalation or unauthorized access was demonstrated during this assessment.

## 7. Key Technical Observations

### 7.1 Local Accounts and Password Policy

The local account review identified multiple administrative group members and enabled accounts configured not to require passwords.

The local security policy review also established:

- Minimum password length: 0.
- Password complexity: disabled.
- Password history: 0 remembered passwords.
- Account lockout threshold: 10 invalid attempts.
- Lockout duration: 10 minutes.
- Lockout counter reset: 10 minutes.

An account's `PasswordRequired` property being false does not establish that its password is blank. No blank-password authentication was attempted.

**Security significance:** Weak password policy settings can reduce resistance to password guessing and reuse. Administrative group membership should also be restricted to accounts with a legitimate operational requirement.

### 7.2 Operating-System Lifecycle

The assessed endpoint was running Windows 11 Pro 23H2, build 22631.6199.

Windows 11 Pro 23H2 reached the end of servicing on 11 November 2025. At the assessment date, this release was outside its normal support lifecycle.

**Security significance:** Unsupported operating-system releases do not receive normal security updates for that edition and release. Migration to a supported Windows release is recommended.

### 7.3 NTFS and Application Permissions

The assessment identified an OBS Studio installation with globally registered Vulkan layer configuration files and associated DLLs.

Standard Users had write permissions on the relevant OBS graphics-hook components.

The files were identified as OBS Project components with valid Authenticode signatures. Their presence and signatures did not remove the permission concern.

However, the assessment did not demonstrate that an unprivileged user could cause a privileged process to load a modified component.

**Security significance:** Writable components referenced by globally registered application configuration may create a security risk. Further controlled testing would be required to establish an exploitable privilege-escalation path.

Additional application directories inherited certain child-creation permissions. These permissions were documented without incorrectly treating them as unrestricted write access to every existing file.

### 7.4 Windows Services

The service inventory included IIS-related services, Print Spooler, Remote Registry, OpenSSH Agent, Nessus and other Windows services.

An unquoted service path was identified for a Windows service executable. However, inspection of the executable and parent-directory permissions did not establish that standard users could write to the relevant locations.

Consequently, the unquoted path was not reported as a confirmed exploitable privilege-escalation vulnerability.

### 7.5 IIS and FTP

The endpoint contained two IIS websites:

- Default Web Site, using the default IIS web root.
- Localhost, using `C:\FTP` as its physical path.

The FTP configuration revealed:

- Basic Authentication enabled.
- TLS permitted but not required for control and data channels.
- Wildcard user authorization with Read and Write permissions.
- Authenticated Users granted Modify permissions on the FTP directory and inherited descendants.
- IP access restrictions allowing unlisted addresses.

The configuration represented an overly broad authorization and permission model.

The intended FTP training account could not be established. Remediation was therefore deferred to avoid disrupting the existing training environment or removing required access.

The presence of these settings does not establish anonymous FTP access or prove that an unauthenticated remote user could write files.

## 8. Remediation Actions

Three security improvements were applied and verified.

### WSA-12 — Enable Windows Defender Firewall

**Original condition:** Domain, Private and Public firewall profiles were disabled.

**Action:** Enabled all three firewall profiles.

**Verification:** Confirmed that all profiles were enabled, with inbound traffic blocked by default and outbound traffic allowed.

### WSA-13 — Disable Unnecessary Inbound HTTP Rule

**Original condition:** An enabled IIS inbound HTTP firewall rule allowed TCP port 80 traffic.

**Action:** Disabled the specific inbound HTTP rule after establishing that the training endpoint did not require inbound HTTP access.

**Verification:** Confirmed that the rule was disabled in the effective firewall policy.

IIS was not uninstalled. The FTP service was not modified.

### WSA-14 — Restore Microsoft Defender Protections

**Original condition:** Local Group Policy settings disabled real-time protection, behavior monitoring and IOAV protection.

**Action:** Returned the relevant Local Group Policy settings to Not Configured, refreshed policy and restarted the endpoint.

Additional protection settings were reviewed and adjusted.

**Verification:** Confirmed:

- Antivirus enabled.
- Real-time protection enabled.
- Behavior monitoring enabled.
- IOAV protection enabled.
- Tamper Protection enabled.
- Cloud-delivered protection enabled.
- Potentially unwanted application protection set to Block.

Prompt-based sample submission was retained.

## 9. Post-Remediation Verification

Post-remediation checks confirmed the following:

| Security Control | Result |
|---|---|
| Domain firewall profile | Enabled |
| Private firewall profile | Enabled |
| Public firewall profile | Enabled |
| Default inbound firewall action | Block |
| Default outbound firewall action | Allow |
| Inbound HTTP firewall rule | Disabled |
| Microsoft Defender Antivirus | Enabled |
| Real-time protection | Enabled |
| Behavior monitoring | Enabled |
| IOAV protection | Enabled |
| Tamper Protection | Enabled |
| PUA protection | Enabled |

Network connectivity was also checked after firewall changes.

The endpoint successfully reached the NAT gateway and the private VMware host interface through their respective network interfaces.

These checks establish the tested connectivity only; they do not prove that every laboratory service or VM-to-VM communication path was unaffected.

## 10. Residual Risks and Outstanding Recommendations

The following items remain open or require additional investigation:

1. Review local administrator membership and remove unnecessary administrative access.
2. Establish an appropriate password policy, including minimum length, complexity and password history.
3. Review enabled accounts and determine whether they remain operationally necessary.
4. Investigate the expired SMB account password with the intended account owner.
5. Upgrade the endpoint to a supported Windows release.
6. Review OBS Vulkan component permissions and determine whether the application requires global registration.
7. Review application-directory permissions where child creation is permitted.
8. Identify the legitimate FTP training account before modifying FTP authorization or NTFS permissions.
9. Require FTP TLS and restrict authorization to explicitly approved users and directories.
10. Reassess inbound firewall requirements as the training environment evolves.

## 11. Assessment Limitations

- Testing was limited to the designated Windows 11 training endpoint.
- No production environment was assessed.
- No successful privilege escalation was demonstrated.
- No blank-password authentication was attempted.
- No anonymous FTP access was demonstrated.
- FTP remediation was deferred because the intended training account was unknown.
- The OBS permission issue was confirmed, but its exploitation was not established.
- Network verification covered the specific gateway and host-interface connectivity checks documented above.
- Findings reflect the configuration observed on the assessment date and may change after system updates or configuration modifications.

## 12. Conclusion

The assessment identified weaknesses in local password policy, account configuration, application permissions, FTP authorization and operating-system lifecycle management.

It also identified important endpoint protection weaknesses that were successfully remediated.

Three remediation actions were completed and verified:

- Windows Defender Firewall profiles enabled.
- Unnecessary inbound HTTP firewall allowance disabled.
- Microsoft Defender protections restored.

The work demonstrates a practical Windows endpoint security assessment process: inspect configuration, establish evidence, evaluate impact conservatively, remediate within scope and verify the result.

The assessment deliberately distinguishes between a confirmed configuration weakness and a demonstrated security exploit. This distinction is essential to producing technically defensible security findings.

## 13. Evidence and Portfolio Publication

### Assessment Documentation

| Document | Description |
|---|---|
| [Findings Register](Evidence/Findings/FINDINGS-REGISTER.md) | Consolidated register of all 14 assessment findings and their remediation status. |

### Remediation Evidence

| Document | Description |
|---|---|
| [WSA-12 — Firewall Remediation](Evidence/Remediation/WSA-12-FIREWALL-REMEDIATION.md) | Firewall profile enablement and post-remediation verification. |
| [WSA-13 — HTTP Rule Remediation](Evidence/Remediation/WSA-13-HTTP-RULE-REMEDIATION.md) | Disabling the unnecessary inbound HTTP firewall rule. |
| [WSA-14 — Defender Remediation](Evidence/Remediation/WSA-14-DEFENDER-REMEDIATION.md) | Restoring Microsoft Defender protections and verifying configuration. |

### Publication and Evidence Handling

Before public publication:

- Remove personal usernames and account identifiers.
- Sanitize hostnames, IP addresses and environment-specific details.
- Exclude passwords, keys, tokens and other secrets.
- Do not publish raw machine-specific configuration files unnecessarily.
- Preserve enough command output and verification evidence to make the assessment reproducible.
- Clearly label illustrative examples and sanitized evidence.

The evidence directory currently contains the findings register and three remediation records. Screenshots and additional raw assessment evidence are not included in this publication set.

---

**Project 06 — Windows Security Assessment**
*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
