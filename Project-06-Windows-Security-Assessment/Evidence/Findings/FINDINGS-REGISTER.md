# Project 06 — Windows Security Assessment
## Findings Evidence Register

**Assessment date:** 17 December 2026
**Target:** Dedicated Windows 11 Pro 23H2 training VM
**Purpose:** Index findings, supporting evidence and remediation status.

> This register distinguishes verified configuration weaknesses from demonstrated security impact. No successful privilege escalation or unauthorized access was established.

| ID | Finding | Evidence examined | Assessment | Remediation status |
|---|---|---|---|---|
| WSA-01 | Three local Administrators group members | Local group membership enumeration | Membership verified; necessity of each account not established | Open |
| WSA-02 | Enabled administrator configured not to require a password | Local account properties | Configuration verified; blank password not established | Open |
| WSA-03 | Enabled standard accounts configured not to require a password | Local account properties | Configuration verified; blank passwords not established | Open |
| WSA-04 | Minimum password length set to zero | `net accounts`; security policy export | Confirmed policy weakness | Open |
| WSA-05 | Password complexity disabled | Security policy export | Confirmed policy weakness | Open |
| WSA-06 | Password history disabled | Security policy export | Confirmed policy weakness | Open |
| WSA-07 | SMB account password expiration date had passed | Local account properties | Expiration verified; operational impact unresolved | Open |
| WSA-08 | Windows 11 Pro 23H2 outside normal servicing lifecycle | OS version and lifecycle information | Confirmed lifecycle risk | Open |
| WSA-09 | OBS Vulkan components writable by standard Users and globally registered | NTFS ACLs, registry entries, component signatures and file properties | Misconfiguration confirmed; exploitation not established | Open |
| WSA-10 | Application directories inherit certain user child-creation permissions | NTFS ACL inspection | Permissions verified; security impact not established | Open |
| WSA-11 | Broad FTP authorization and directory permissions; TLS optional | IIS configuration, FTP authorization, directory ACLs | Misconfiguration confirmed; anonymous access not established; remediation deferred | Deferred |
| WSA-12 | Windows Defender Firewall profiles disabled | Effective firewall profile configuration | Original weakness confirmed | Remediated and verified |
| WSA-13 | Broad inbound HTTP firewall allowance | Effective inbound firewall rule configuration | Original exposure confirmed | Remediated and verified |
| WSA-14 | Microsoft Defender protections disabled through Local Group Policy | Group Policy results, registry policy and Defender status | Original weakness confirmed | Remediated and verified |

---

## Evidence handling requirements

For each finding, retain the following where available:

1. Original command or inspection method.
2. Relevant raw output in the private `Raw-Evidence/` directory.
3. Sanitized supporting evidence in the appropriate public evidence directory.
4. Assessment interpretation and limitations.
5. Remediation details, if applicable.
6. Post-remediation verification, where performed.

## Evidence status

The register is an index, not proof by itself. Supporting evidence must be retained before a finding is represented as independently reproducible.

Do not invent missing evidence, infer successful exploitation from configuration alone, or publish sensitive machine-specific information.

## Severity classification

No numeric severity or CVSS score is assigned in this register. Severity should be established only after assessing realistic attack prerequisites, exposure, impact and available evidence.
