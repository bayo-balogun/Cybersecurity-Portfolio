# Project 07 — Active Directory Security Assessment

**Assessment Area:** Active Directory, Identity and Access Management
**Platform:** Windows Server 2022 Standard
**Build:** 20348
**Assessment Date:** 18 December 2026
**Assessment Type:** Read-Only Active Directory Security Assessment
**Environment:** Isolated VMware Fusion Training Lab
**Status:** Assessment completed; findings documented; no remediation performed

---

## 1. Project Overview

This project documents a hands-on security assessment of a Windows Server 2022 Active Directory domain-controller environment.

The assessment examined domain and forest configuration, privileged group membership, password policy, security auditing, Windows security events, Kerberos configuration and activity, service principal names, delegation, Active Directory permissions, LDAP security and directory replication.

The objective was to identify security weaknesses and monitoring gaps, examine relevant security evidence, distinguish confirmed configuration issues from unproven security impacts, and document appropriate recommendations.

The assessment was deliberately read-only. No domain accounts, group memberships, access-control entries, password policies, audit settings, Kerberos settings or server configurations were modified.

## 2. Objectives

- Establish the Active Directory domain and forest baseline.
- Identify domain controllers and determine the ownership of FSMO roles.
- Review privileged group membership and administrative exposure.
- Assess domain password and account-lockout policies.
- Examine effective security auditing and event-log configuration.
- Review authentication and Kerberos service-ticket activity.
- Inventory service principal names and delegation configurations.
- Inspect selected Active Directory access-control entries.
- Assess LDAP signing configuration and anonymous LDAP access.
- Review directory replication topology and metadata.
- Document findings, limitations and recommended security improvements.

## 3. Scope

### In scope

- Dedicated Windows Server 2022 Active Directory training environment.
- Active Directory domain and forest configuration.
- Domain-controller and FSMO role inventory.
- Privileged groups and selected user accounts.
- Default domain password policy and fine-grained password policies.
- Effective Advanced Audit Policy configuration.
- Windows Security and Directory Service event logs.
- Kerberos authentication and service-ticket events.
- Service principal names and delegation attributes.
- Selected domain-root and directory-object ACLs.
- LDAP signing configuration and controlled anonymous LDAP tests.
- Replication topology and selected replication metadata.

### Out of scope

- Production Active Directory environments.
- Unauthorized access or exploitation.
- Password spraying, credential theft or destructive testing.
- Modification of domain accounts, groups or permissions.
- Changes to domain password or account-lockout policy.
- Changes to LDAP, Kerberos or audit configuration.
- Changes to replication topology or domain-controller roles.
- Remediation of identified weaknesses during this assessment.
- The separate Windows endpoint assessment documented in Project 06.

## 4. Methodology

The assessment followed a structured, evidence-led process:

1. **Establish scope:** Confirm the designated domain controller and the boundaries of authorized testing.
2. **Establish baseline:** Identify domain, forest, operating-system and domain-controller configuration.
3. **Enumerate:** Inspect privileged groups, accounts, policies, SPNs and delegation settings.
4. **Inspect:** Review effective audit policy, event logs, LDAP configuration and directory permissions.
5. **Validate:** Use targeted read-only queries and controlled LDAP tests to examine specific observations.
6. **Correlate:** Compare configuration, event records and directory metadata rather than relying on isolated indicators.
7. **Evaluate:** Separate confirmed weaknesses from monitoring gaps, contextual observations and unproven impact.
8. **Document:** Record evidence, limitations, assessment conclusions and recommended next steps.

## 5. Tools and Technologies

| Tool / Technology | Assessment Use |
|---|---|
| Windows PowerShell | Active Directory inspection and security analysis |
| ActiveDirectory PowerShell module | Domain, forest, account, group and directory-object enumeration |
| Get-ADDomain / Get-ADForest | Domain and forest baseline |
| Get-ADUser / Get-ADGroup | Account and group inspection |
| Get-ADObject | Directory-object and attribute inspection |
| Get-ADDomainController | Domain-controller inventory |
| Get-ADPrincipalGroupMembership | Principal group-membership review |
| Get-WinEvent | Security and Directory Service event analysis |
| auditpol | Effective Advanced Audit Policy inspection |
| secedit | Effective security-policy export |
| gpresult | Resultant Group Policy inspection |
| repadmin | Replication topology and metadata inspection |
| setspn | Service principal name inventory |
| System.DirectoryServices.Protocols | Controlled LDAP bind and search tests |
| Registry inspection | LDAP signing and related configuration review |
| VMware Fusion | Isolated virtual-machine environment |

## 6. Assessment Summary

The investigation identified weaknesses and observations across several areas:

- Domain password policy permits zero minimum password length, has complexity disabled and retains no password history.
- Domain account lockout is not enabled through the default domain policy.
- LDAP signing is not required by the inspected domain-controller configuration.
- Several useful security-auditing subcategories are not enabled, limiting visibility into selected authentication failures, directory changes and process activity.
- An explicit Anonymous Logon access-control entry on the domain root grants selected permissions and is inherited by the Domain Controllers OU and its computer object. Its practical impact was not established.
- Anonymous LDAP binding was accepted, and a domain naming attribute was readable. Anonymous access to the tested user object was not demonstrated.
- The domain environment has a single domain controller, so it has no second domain controller providing directory-service redundancy.

These observations have different security implications. They should not all be interpreted as confirmed vulnerabilities.

No successful unauthorized access, privilege escalation, anonymous directory modification, Kerberoasting or replication failure was demonstrated.

## 7. Key Technical Observations

### 7.1 Domain and Forest Baseline

The environment contained one Active Directory domain and one forest, operating at Windows Server 2016 domain and forest functional levels.

The assessed domain controller held all five FSMO roles and was the domain's Global Catalog.

The domain-controller services examined, including Active Directory Domain Services, DNS, Netlogon and Kerberos Key Distribution Center, were running.

The single-domain-controller design is relevant to availability and recovery planning. It is an architectural limitation, not evidence of a replication malfunction.

### 7.2 Privileged Access

The assessment inspected membership of important administrative groups, including:

- Domain Admins.
- Enterprise Admins.
- Schema Admins.
- Builtin Administrators.
- Account Operators.
- Server Operators.
- Backup Operators.
- DnsAdmins.

The built-in Administrators group contained several individual training accounts and nested administrative groups.

The purpose of the individual training accounts was clarified during the assessment. The accounts were legitimate components of the training environment, including an account created for authenticated vulnerability scanning.

Their presence was therefore not classified as unauthorized activity. However, the necessity and scope of their administrative privileges remain appropriate subjects for a separate privilege-review exercise.

### 7.3 Password and Account Policy

The default domain password policy contained the following settings:

- Minimum password length: 0.
- Password complexity: disabled.
- Password history: 0.
- Maximum password age: unlimited.
- Account lockout threshold: 0.
- Reversible password encryption: disabled.

No fine-grained password policies were returned by the policy inventory.

The effective security-policy export corroborated the relevant password and lockout settings.

**Security significance:** The absence of a minimum password length, complexity enforcement and password history weakens the domain's password controls. A lockout threshold of zero means the default policy does not impose account lockout after repeated failed attempts.

The absence of password expiration should be assessed in the context of the organization's password-management approach. It is not, by itself, proof of a vulnerability.

### 7.4 Security Auditing and Event Visibility

The effective Advanced Audit Policy configuration was examined across Account Logon, Logon/Logoff, Directory Service Access, Account Management and Detailed Tracking.

The assessment identified several visibility gaps:

- Credential Validation failure auditing was not enabled.
- Kerberos Authentication Service failure auditing was not enabled.
- Kerberos Service Ticket Operations failure auditing was not enabled.
- Directory Service Changes auditing was not enabled.
- Process Creation auditing was not enabled.
- Several other audit subcategories were also not enabled.

Successful security-group management auditing was enabled. Therefore, the absence of the separate Logon/Logoff Group Membership subcategory must not be misrepresented as proof that group membership changes were unaudited.

The Security event log was enabled with a 128 MiB maximum size and circular overwrite behavior. The retained records covered approximately 279 days at the time inspected. No evidence of current log-capacity pressure was established.

**Security significance:** Missing failure and process-creation auditing can reduce the ability to investigate authentication attacks and reconstruct selected activity. The actual impact depends on other logging sources and monitoring controls.

### 7.5 Kerberos and Service Principal Names

The assessment reviewed sampled Kerberos events, account encryption attributes and domain SPN registrations.

The sampled TGT and service-ticket events showed successful requests using AES256 encryption. The sampled events originated from the domain controller's local loopback address.

The SPN inventory identified the domain controller's expected service registrations and the `krbtgt` account's password-change SPN. No ordinary user service account with an SPN was identified in the inventory.

The domain-controller computer account supported RC4 as well as AES encryption types. However, no RC4-encrypted ticket was observed in the sampled events.

**Security significance:** The presence of RC4 support is a hardening observation, not proof that RC4 was used or that a Kerberos attack was successful. No obvious ordinary user-account Kerberoasting target was identified in the current inventory.

### 7.6 Delegation and Directory Permissions

The delegation inventory examined unconstrained delegation, traditional constrained delegation and resource-based constrained delegation.

The only unconstrained-delegation result was the domain controller itself. No additional constrained or resource-based constrained-delegation entries were identified by the queries performed.

The domain-root ACL review identified an explicit Anonymous Logon ACE granting ReadProperty, WriteProperty and GenericExecute. The ACE was inherited by the Domain Controllers OU and its computer object.

The same ACE was not observed on the three individually tested user and group objects or at the Configuration and Schema naming-context roots.

The presence of an unrestricted object-type GUID does not mean the ACE grants unrestricted control of Active Directory. Its actual effect depends on the specific access masks, object, attribute and directory authorization checks.

**Security significance:** The inherited Anonymous Logon WriteProperty permission warrants further investigation. The assessment did not demonstrate that anonymous LDAP could modify directory attributes or perform an unauthorized operation.

### 7.7 LDAP Security and Anonymous Access

The inspected LDAP server signing registry value was `1`, which represents a configuration that does not require LDAP signing.

Directory Service event 2886 also reported that the directory server could be more securely configured by requiring signing for relevant LDAP binds and protecting simple binds over cleartext connections.

The available event review did not establish that unsigned LDAP binds had actually occurred. Detailed LDAP interface diagnostic logging was disabled, so the absence of client-specific event 2889 records cannot be treated as proof that no such binds occurred.

Controlled LDAP tests established that:

- An anonymous LDAP bind was accepted.
- An anonymous RootDSE base search succeeded, but the requested RootDSE attributes were not returned in the test.
- An anonymous domain-root search succeeded and a single-attribute query reproducibly returned the domain naming attribute.
- An anonymous search for a selected user object returned zero entries.
- An authenticated control test returned the user object and its `sAMAccountName` attribute.

These results establish limited anonymous LDAP visibility, not unrestricted directory enumeration. No anonymous write or modification was demonstrated.

## 8. Remediation Status and Recommendations

No remediation was performed during Project 07.

The following actions are recommended for a separately authorized hardening phase:

1. Establish a suitable domain password policy, including an appropriate minimum password length, password history and complexity approach.
2. Review account-lockout protections and select thresholds that balance attack resistance and operational availability.
3. Review privileged group membership and verify that each administrative privilege is necessary for its intended training or operational purpose.
4. Enable and validate appropriate failure auditing for credential validation and Kerberos authentication and service-ticket activity.
5. Evaluate Directory Service Changes auditing and the required object SACLs.
6. Evaluate process-creation auditing and any associated command-line logging requirements.
7. Review LDAP signing and channel-binding requirements, including client compatibility, before enforcement.
8. Investigate the inherited Anonymous Logon ACE and determine its origin and effective impact before considering any ACL change.
9. Review the domain controller's RC4 support and develop a compatibility-tested encryption-hardening plan.
10. Consider a second domain controller and appropriate backup and recovery arrangements if availability and resilience are required.
11. Establish an appropriate event-log retention, forwarding and evidence-preservation strategy.

These are recommendations for future review, not changes made during this assessment.

## 9. Assessment Limitations

- Testing was limited to the designated Active Directory training environment.
- The environment contained a single domain controller.
- All assessment activity was intended to be read-only.
- No production systems or networks were assessed.
- No account, group, ACL, password-policy, LDAP, Kerberos or replication configuration was changed.
- No successful privilege escalation or unauthorized directory modification was demonstrated.
- Event samples do not establish that unobserved events never occurred.
- Kerberos conclusions are limited to the sampled events and current SPN inventory.
- The Anonymous Logon ACE was identified, but its practical security impact was not demonstrated.
- Anonymous LDAP testing established limited disclosure and search behavior only.
- The historical OpenVAS scan configuration and original scan targets could not be reconstructed from the deployment artifacts available for inspection.
- Findings reflect the configuration observed on the assessment date and may change after subsequent configuration or software updates.

## 10. Conclusion

The Active Directory assessment identified weaknesses in domain password policy and LDAP signing configuration, alongside gaps in selected security-auditing capabilities.

It also identified an inherited Anonymous Logon access-control entry requiring further validation, limited anonymous LDAP visibility, and a single-domain-controller architecture.

The Kerberos review did not identify an ordinary user service account with an SPN in the current inventory, and the sampled tickets used AES256. The delegation review did not identify unexpected delegation configurations in the queries performed.

No remediation was performed. The work remained within the agreed read-only assessment boundary.

The project demonstrates a practical Active Directory security assessment process: establish the domain baseline, inspect identity and access controls, examine authentication and directory evidence, correlate observations, assess impact conservatively and document defensible recommendations.

## 11. Evidence and Portfolio Publication

### Assessment Documentation

| Document | Description |
|---|---|
| [Findings Register](Evidence/Findings/FINDINGS-REGISTER.md) | Consolidated register of findings, evidence and assessment status. |
| [AD-01 — Domain Baseline](Evidence/Assessment/AD-01-DOMAIN-BASELINE.md) | Domain, forest, domain-controller and FSMO baseline. |
| [AD-02 — Privileged Access](Evidence/Assessment/AD-02-PRIVILEGED-ACCESS.md) | Privileged group membership and account review. |
| [AD-03 — Password Policy](Evidence/Assessment/AD-03-PASSWORD-POLICY.md) | Domain password and account-lockout policy assessment. |
| [AD-04 — Audit Policy](Evidence/Assessment/AD-04-AUDIT-POLICY.md) | Advanced auditing and event-log review. |
| [AD-05 — Kerberos](Evidence/Assessment/AD-05-KERBEROS.md) | Kerberos events, SPNs and encryption configuration. |
| [AD-06 — Delegation and ACLs](Evidence/Assessment/AD-06-DELEGATION-AND-ACLs.md) | Delegation inventory and selected directory permissions. |
| [AD-07 — LDAP Security](Evidence/Assessment/AD-07-LDAP-SECURITY.md) | LDAP signing, diagnostic logging and anonymous access tests. |
| [AD-08 — Replication](Evidence/Assessment/AD-08-REPLICATION.md) | Domain-controller topology and replication metadata. |

### Remediation Documentation

| Document | Description |
|---|---|
| [Remediation Plan](Evidence/Remediation/REMEDIATION-PLAN.md) | Recommended future hardening actions; no changes were applied. |

### Publication and Evidence Handling

Before public publication:

- Sanitize domain names, hostnames, IP addresses and account identifiers where appropriate.
- Exclude passwords, keys, tokens and other secrets.
- Do not publish raw machine-specific configuration or sensitive directory data unnecessarily.
- Keep raw evidence in the Git-ignored `Raw-Evidence/` directory.
- Preserve relevant command output and verification evidence privately.
- Clearly distinguish observed facts, interpretation, limitations and recommendations.
- Do not present unverified impact as demonstrated exploitation.

---

**Project 07 — Active Directory Security Assessment**
*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
