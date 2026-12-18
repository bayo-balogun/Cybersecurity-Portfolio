# AD Assessment 07 — LDAP Security Review

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only LDAP configuration and access assessment

## 2. Objective

Evaluate LDAP signing configuration, relevant diagnostic logging, anonymous LDAP binding behavior and the information returned by selected anonymous and authenticated directory searches.

## 3. Assessment Methods

The following read-only methods and tests were used:

- Inspection of the NTDS Parameters registry configuration.
- Inspection of LDAP diagnostic logging configuration.
- Review of Directory Service events 2886, 2887, 2888 and 2889.
- `gpresult` inspection for LDAP signing policy.
- Controlled LDAPv3 connection tests using `System.DirectoryServices.Protocols`.
- Anonymous LDAP bind and RootDSE search.
- Anonymous search against the domain naming-context root.
- Anonymous search against a selected training-user object.
- Authenticated LDAP search as a control comparison.

Tests were limited to read-only LDAP operations. No directory attributes were modified.

## 4. Verified Results

### LDAP Signing Configuration

The inspected registry value was:

`LDAPServerIntegrity = 1`

For this setting, a value of 1 represents None: LDAP signing is not required.

The Group Policy inspection did not identify an explicit LDAP server signing requirement.

Directory Service Event 2886 was present in the reviewed event records. It warned that the directory server could be hardened by requiring signing for applicable SASL LDAP binds and rejecting simple binds over unprotected connections.

No corresponding events 2887, 2888 or 2889 were returned by the reviewed queries.

The absence of these events in the collected results does not establish that unsigned LDAP connections never occurred.

### LDAP Diagnostic Logging

The NTDS Diagnostics setting named `16 LDAP Interface Events` was set to zero.

Detailed LDAP interface diagnostic logging was therefore not enabled through this setting. This limits the availability of detailed client information from LDAP diagnostic events such as 2889.

The absence of event 2889 was interpreted in this logging context rather than as proof that no unsigned LDAP binds occurred.

### Anonymous LDAP Binding

A controlled LDAPv3 connection using anonymous authentication was accepted.

The RootDSE base search returned a successful LDAP result and one directory entry, but the requested attributes were not returned in the inspected response.

A separate anonymous base search against the domain naming-context root returned a successful result and one entry.

A single-attribute query reproducibly returned the domain naming attribute `dc`, disclosing the lab domain's short naming component.

### Anonymous User-Object Search

An anonymous search was performed against a selected training-user object.

Observed result:

- LDAP result code: Success.
- Entries returned: 0.
- No explicit access-denied error was returned.
- No user attributes were disclosed by this search.

The result did not demonstrate anonymous access to the selected user object or its attributes.

### Authenticated Control Test

An authenticated LDAP connection using Negotiate authentication was used as a control.

The bind succeeded.

The equivalent user-object search returned one entry. A single-attribute request returned the expected account-name attribute.

This control established that the tested object existed and was retrievable through the authenticated connection.

### LDAP Channel Binding

The inspected NTDS Parameters registry path did not contain a populated `LdapEnforceChannelBinding` value.

The effective channel-binding configuration was not independently established from the available evidence. No definitive conclusion about channel-binding enforcement is made in this assessment.

## 5. Assessment Interpretation

The LDAP signing configuration is a confirmed hardening weakness: the domain controller does not require LDAP signing.

Event 2886 corroborated the configuration concern. It is a configuration warning, not proof that an attacker successfully used an unsigned LDAP connection.

Before requiring signing, administrators should identify dependent applications and clients and assess compatibility.

Anonymous LDAP binding was accepted. The tested anonymous queries disclosed limited domain-root information, including the `dc` attribute.

The anonymous user-object search returned no entries, while the authenticated control returned the object and its requested account-name attribute.

The collected results therefore support a limited anonymous information-disclosure observation. They do not establish broad anonymous directory enumeration, anonymous access to user attributes or anonymous directory modification.

LDAP diagnostic logging was insufficient to obtain detailed client information from event 2889 through the inspected setting.

The effective channel-binding configuration remains undetermined.

## 6. Limitations

- Tests were limited to selected LDAP objects and attributes.
- No exhaustive anonymous directory enumeration was performed.
- No anonymous LDAP write operation was attempted.
- The absence of events in the reviewed results does not establish that the corresponding activity never occurred.
- LDAP signing compatibility across all domain clients was not assessed.
- Effective channel-binding enforcement was not independently verified.
- No LDAP configuration, registry value, diagnostic setting or directory object was changed.

## 7. Recommended Follow-up

- Inventory LDAP clients and applications before enforcing LDAP signing.
- Review Directory Service events and client dependencies for unsigned or unprotected LDAP connections.
- Plan and test LDAP signing enforcement through an approved change process.
- Evaluate channel-binding requirements and compatibility separately.
- Review whether anonymous LDAP access is required for any legitimate application.
- Restrict anonymous directory information disclosure to the minimum necessary.
- Consider enabling appropriate LDAP diagnostic logging during controlled troubleshooting.
- Revalidate anonymous and authenticated access after any approved configuration changes.

Do not enforce LDAP signing, change channel-binding settings or remove anonymous permissions without compatibility assessment, approval and post-change verification.

## 8. Assessment Status

**Result:** LDAP signing not required. Anonymous LDAP binding accepted, with limited domain-root information disclosure demonstrated. Anonymous user-attribute access and directory modification were not demonstrated.

**Remediation:** Not performed.

**Evidence classification:** Registry configuration, Directory Service events and controlled LDAP search results inspected through read-only methods.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
