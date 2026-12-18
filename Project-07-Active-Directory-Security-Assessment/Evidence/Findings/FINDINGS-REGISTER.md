# Project 07 — Active Directory Security Assessment
## Findings and Observations Register

**Assessment Date:** 18 December 2026
**Target:** Windows Server 2022 Standard domain controller
**Domain:** CEH training domain
**Assessment Type:** Read-only Active Directory security assessment
**Purpose:** Consolidate verified findings, security observations, evidence and recommended follow-up actions.

> This register distinguishes confirmed configuration weaknesses from monitoring gaps, informational observations and issues requiring further validation. No domain configuration changes or remediation actions were performed.

---

## 1. Findings Summary

| ID | Finding | Classification | Status |
|---|---|---|---|
| AD-01 | Weak domain password and account-lockout policy | Confirmed security weakness | Open |
| AD-02 | LDAP signing not required | Confirmed security weakness | Open |
| AD-03 | Authentication failure auditing gaps | Monitoring gap | Open |
| AD-04 | Directory Service Changes auditing disabled | Monitoring gap | Open |
| AD-05 | Process Creation auditing disabled | Monitoring gap | Open |
| AD-06 | Inherited Anonymous Logon permissions | Requires further validation | Open |
| AD-07 | Limited anonymous LDAP information disclosure | Confirmed observation | Open |
| AD-08 | Single-domain-controller architecture | Availability observation | Informational |
| AD-09 | RC4 encryption capability present | Hardening observation | Informational |
| AD-10 | Privileged training-account membership | Contextual privilege observation | Review required |

---

## 2. Detailed Findings

### AD-01 — Weak Domain Password and Account-Lockout Policy

**Classification:** Confirmed security weakness
**Status:** Open
**Evidence sources:** `Get-ADDefaultDomainPasswordPolicy`; effective security policy exported using `secedit`.

**Verified configuration:**

- Minimum password length: 0.
- Password complexity: disabled.
- Password history: 0.
- Maximum password age: unlimited.
- Account lockout threshold: 0.
- Reversible password encryption: disabled.

No fine-grained password policies were returned by the inventory. The inspected accounts therefore used the default domain policy.

**Assessment:** The absence of a minimum password length, complexity enforcement and password history weakens domain password controls. A lockout threshold of zero means the default domain policy does not impose account lockout following repeated failed authentication attempts.

The absence of password expiration is recorded as contextual policy information, not independently classified as a vulnerability.

**Recommended action:** Establish an appropriate domain password policy and review account-lockout protections in a separately authorized hardening phase.

**Remediation status:** Not performed.

### AD-02 — LDAP Signing Not Required

**Classification:** Confirmed security weakness
**Status:** Open
**Evidence sources:** NTDS registry configuration; Directory Service event 2886; Group Policy inspection.

**Verified configuration:**

- `LDAPServerIntegrity` registry value: `1`.
- Windows interprets this value as not requiring LDAP signing.
- Directory Service event 2886 reported that the directory server could be more securely configured by requiring signing for relevant LDAP binds.

**Assessment:** The inspected configuration does not require LDAP signing. This can expose relevant LDAP communications to risks associated with unsigned connections, depending on the client, connection type and network conditions.

The event 2886 warning establishes a configuration concern. It does not prove that unsigned LDAP binds actually occurred.

**Recommended action:** Identify LDAP clients and assess compatibility before requiring signing. Review channel-binding requirements separately.

**Remediation status:** Not performed.

### AD-03 — Authentication Failure Auditing Gaps

**Classification:** Monitoring and detection gap
**Status:** Open
**Evidence source:** `auditpol` effective Advanced Audit Policy output.

**Verified configuration:**

- Credential Validation failure auditing: not enabled.
- Kerberos Authentication Service failure auditing: not enabled.
- Kerberos Service Ticket Operations failure auditing: not enabled.
- Corresponding success auditing was enabled.

**Assessment:** The absence of these failure-auditing settings reduces visibility into selected failed authentication activity.

The sampled successful Kerberos events do not establish that authentication failures never occurred. The absence of failure auditing limits what can be concluded from the available event records.

**Recommended action:** Review and enable appropriate failure auditing for credential validation and Kerberos authentication and service-ticket operations.

**Remediation status:** Not performed.

### AD-04 — Directory Service Changes Auditing Disabled

**Classification:** Monitoring and detection gap
**Status:** Open
**Evidence source:** `auditpol /get /category:"DS Access"`.

**Verified configuration:**

- Directory Service Changes: No Auditing.
- Directory Service Access: Success.

**Assessment:** The effective audit configuration does not enable the Directory Service Changes subcategory. This can reduce visibility into modifications to Active Directory objects and attributes.

Directory Service Access auditing is a separate subcategory and was enabled for success events. Relevant object access auditing also depends on suitable SACL configuration.

**Recommended action:** Evaluate Directory Service Changes auditing and apply appropriate SACLs to security-sensitive directory objects where justified.

**Remediation status:** Not performed.

### AD-05 — Process Creation Auditing Disabled

**Classification:** Monitoring and detection gap
**Status:** Open
**Evidence sources:** `auditpol`; registry inspection; Group Policy result and report inspection.

**Verified configuration:**

- Process Creation: No Auditing.
- Process Termination: No Auditing.
- The inspected command-line process auditing registry value was absent.
- The policy-source investigation did not establish a definitive originating GPO.

**Assessment:** Process creation events are not enabled through the effective audit configuration examined. This reduces visibility into process execution and can complicate investigation of selected attack techniques.

The source of the effective configuration was not conclusively attributed to a particular Group Policy object.

**Recommended action:** Evaluate process-creation auditing and command-line inclusion, considering event volume, privacy and log retention.

**Remediation status:** Not performed.

### AD-06 — Inherited Anonymous Logon Permissions

**Classification:** Requires further validation
**Status:** Open
**Evidence source:** Active Directory domain-root access-control list inspection.

**Verified configuration:**

An explicit Anonymous Logon ACE was identified on the domain root:

- ReadProperty.
- WriteProperty.
- GenericExecute.
- Access control type: Allow.
- Object type: unrestricted GUID.
- Inheritance: ContainerInherit.
- Inherited object type: unrestricted GUID.
- Original entry: not inherited.

The ACE was observed as inherited on the Domain Controllers OU and the assessed domain controller computer object.

It was not observed on the individually tested BUILTIN-ADMIN, krbtgt or Domain Admins objects, or at the Configuration and Schema naming-context roots.

**Assessment:** The inherited WriteProperty permission warrants investigation. The ACE does not grant GenericAll, and the unrestricted object-type GUID does not mean unrestricted control over Active Directory.

The practical effect depends on the target object, attribute-level permissions, inheritance and directory authorization checks.

No anonymous directory modification was demonstrated.

**Recommended action:** Investigate the ACE's origin and effective permissions on relevant objects. Do not remove or modify the ACE without establishing its purpose and impact.

**Remediation status:** Not performed.

### AD-07 — Limited Anonymous LDAP Information Disclosure

**Classification:** Confirmed security observation
**Status:** Open
**Evidence source:** Controlled anonymous and authenticated LDAP tests using `System.DirectoryServices.Protocols`.

**Verified results:**

- Anonymous LDAP bind was accepted.
- Anonymous RootDSE base search succeeded, but the requested RootDSE attributes were not returned.
- Anonymous domain-root search succeeded.
- A single-attribute anonymous query reproducibly returned `dc=CEH`.
- Anonymous search for the tested training-user object returned zero entries.
- Authenticated control search returned the user object and its `sAMAccountName` attribute.

**Assessment:** Anonymous LDAP access was accepted and limited domain naming information was disclosed.

The tests did not demonstrate anonymous access to the tested user object, unrestricted directory enumeration or anonymous modification.

A successful LDAP search result code alone must not be interpreted as proof that the requested object or attributes were disclosed.

**Recommended action:** Review the intended anonymous LDAP exposure and the domain-root ACL. Validate any proposed restriction against legitimate domain and application requirements.

**Remediation status:** Not performed.

### AD-08 — Single-Domain-Controller Architecture

**Classification:** Availability and resilience observation
**Status:** Informational
**Evidence sources:** `Get-ADDomainController`; `repadmin /replsummary`; `repadmin /showrepl`; NTDS Settings inspection.

**Verified configuration:**

- One domain controller was discovered.
- The assessed domain controller held all five FSMO roles.
- The assessed domain controller was a Global Catalog.
- No inbound replication partner entries were present.
- No additional NTDS connection objects were returned by the inspected query.

**Assessment:** The environment contains one domain controller. Consequently, there is no second domain controller available to provide directory-service redundancy.

The empty replication summary and absence of inbound replication partners are consistent with the single-controller topology. They are not evidence of a replication failure.

**Recommended action:** Consider an additional domain controller and appropriate backup and recovery arrangements if availability and resilience are required.

**Remediation status:** No change performed.

### AD-09 — RC4 Encryption Capability Present

**Classification:** Kerberos hardening observation
**Status:** Informational
**Evidence sources:** `msDS-SupportedEncryptionTypes` inspection; sampled Kerberos events 4768 and 4769.

**Verified configuration and observations:**

- The assessed domain controller computer account's `msDS-SupportedEncryptionTypes` value was 28 decimal (`0x1C`).
- The value includes RC4-HMAC, AES128 and AES256 capability bits.
- Sampled TGT and service tickets used AES256 (`0x12`).
- No RC4-encrypted ticket was observed in the inspected sample.
- The BUILTIN-ADMIN encryption attribute was not set.
- The krbtgt encryption attribute was zero.

**Assessment:** RC4 support is present in the inspected domain-controller computer account configuration. This is a hardening consideration, not proof that RC4 tickets were issued or that Kerberos was compromised.

The sampled events are limited to the records examined and do not establish the encryption type of every ticket in the environment.

**Recommended action:** Review encryption compatibility and develop a controlled hardening plan before changing supported encryption types.

**Remediation status:** Not performed.

### AD-10 — Privileged Training-Account Membership

**Classification:** Contextual privilege observation
**Status:** Review required
**Evidence source:** Direct Active Directory group membership and account-property inspection.

**Verified configuration:**

The Builtin Administrators group contained:

- `SCANNER-ACCOUNT`
- `TRAINING-USER-01`
- `TRAINING-USER-02`
- `TRAINING-USER-03`
- Domain Admins
- Enterprise Admins
- BUILTIN-ADMIN

The four individual accounts were confirmed by the environment owner as legitimate training or vulnerability-scanning accounts. The `SCANNER-ACCOUNT` account was created for authenticated vulnerability scanning.

**Assessment:** The accounts must not be characterized as unauthorized solely because of their group membership.

The exact historical scope of the OpenVAS scan and the original reason for assigning its account administrative privileges could not be reconstructed from the available deployment artifacts.

The necessity of the assigned privileges remains a valid least-privilege review question.

**Recommended action:** Establish the intended role of each account and verify whether its current privilege level is necessary. Do not disable or remove accounts solely on the basis of this observation.

**Remediation status:** No change performed.

---

## 3. Evidence Handling Requirements

For each finding, retain the following where available:

1. Original command or inspection method.
2. Relevant raw output in the private `Raw-Evidence/` directory.
3. Sanitized supporting evidence in the appropriate public evidence directory.
4. Assessment interpretation and technical limitations.
5. Recommended action and remediation status.
6. Post-remediation verification, if a future authorized hardening phase is performed.

The register is an index, not proof by itself. Supporting evidence must be retained before a finding is represented as independently reproducible.

Do not invent missing evidence, infer successful exploitation from configuration alone, or publish sensitive machine-specific information.

## 4. Severity and Classification

No numeric severity or CVSS score is assigned in this register.

The classifications represent the current evidence state:

- **Confirmed security weakness:** A security-relevant configuration weakness was directly verified.
- **Monitoring and detection gap:** An audit or logging setting reduces visibility into selected activity.
- **Requires further validation:** A configuration was verified, but its practical security impact remains unresolved.
- **Confirmed security observation:** A behavior or disclosure was directly reproduced, without necessarily establishing a vulnerability.
- **Informational:** An architectural or hardening observation without demonstrated exploitation.
- **Contextual privilege observation:** A privilege assignment requiring business or training-purpose validation.

Severity should be assigned only after assessing realistic attack prerequisites, exposure, impact, compensating controls and the evidence available.

---

**Project 07 — Active Directory Security Assessment**
*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
