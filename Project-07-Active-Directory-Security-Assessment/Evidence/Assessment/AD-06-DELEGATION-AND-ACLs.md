# AD Assessment 06 — Delegation and Access Control Lists

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only delegation and directory-permission review

## 2. Objective

Review Active Directory delegation configurations and selected directory access-control entries to identify potentially excessive delegation or unusual permissions requiring further validation.

## 3. Assessment Methods

The following read-only methods were used:

- Active Directory PowerShell module.
- LDAP filters for unconstrained delegation indicators.
- Inspection of `msDS-AllowedToDelegateTo`.
- Inspection of `msDS-AllowedToActOnBehalfOfOtherIdentity`.
- `Get-Acl` against selected directory objects.
- Review of access-control entry identities, access masks, inheritance and object-type restrictions.
- Comparison of selected permissions across the domain root, organizational units and directory objects.

The review distinguished configured permissions from demonstrated effective access.

## 4. Verified Results

### Unconstrained Delegation

The domain-wide inventory identified the domain controller computer object as configured for unconstrained delegation.

The inspected `userAccountControl` value was `532480`, which includes the `TRUSTED_FOR_DELEGATION` flag and the server-trust-account flag.

No unexpected user or computer account configured for unconstrained delegation was identified in the collected inventory.

The domain controller's delegation configuration was considered in the context of its domain-controller role.

### Traditional Constrained Delegation

The inventory for objects with populated `msDS-AllowedToDelegateTo` values returned no results.

No traditional constrained-delegation target was identified in the collected results.

### Resource-Based Constrained Delegation

The inventory for objects with populated `msDS-AllowedToActOnBehalfOfOtherIdentity` values returned no results.

No resource-based constrained-delegation configuration was identified in the collected results.

### Domain-Root Access Control

The domain-root access-control review identified an explicit Allow entry for Anonymous Logon.

The entry included these permissions:

- ReadProperty.
- WriteProperty.
- GenericExecute.

The entry was configured with container inheritance and was not marked as inherited on the domain-root object itself.

The inspected entry had unrestricted object-type GUID fields. This does not mean it grants unrestricted control over the directory. The specific access masks and the target object's permission semantics remain relevant.

The entry was also observed as inherited on:

- The Domain Controllers organizational unit.
- The assessed domain controller computer object.

The same Anonymous Logon entry was not identified in the inspected access-control lists for:

- The built-in administrative account.
- The `krbtgt` account.
- Domain Admins.
- The Configuration naming-context root.
- The Schema naming-context root.

## 5. Assessment Interpretation

The delegation inventory did not identify unexpected unconstrained delegation accounts, traditional constrained-delegation targets or resource-based constrained-delegation configurations.

The domain controller's unconstrained delegation flag was interpreted in the context of its domain-controller role rather than automatically classified as an unexpected delegation exposure.

The explicit Anonymous Logon entry on the domain root is an unusual permission configuration that warrants further investigation.

Its WriteProperty permission is significant enough to justify validation of the affected attributes and effective anonymous access.

However, the presence of this ACE alone does not establish that an anonymous user can modify arbitrary directory attributes or perform privileged directory changes.

GenericExecute is not equivalent to GenericAll. The unrestricted object-type GUID fields do not independently grant unrestricted directory control.

The inheritance observed on the Domain Controllers organizational unit and domain controller computer object increases the importance of understanding the entry's origin and effective scope.

No successful anonymous attribute modification or unauthorized directory change was demonstrated during this assessment.

## 6. Limitations

- The review covered selected delegation attributes and directory objects.
- No delegation abuse or impersonation attack was performed.
- The complete effective permission model was not exhaustively evaluated.
- The origin and business justification for the Anonymous Logon ACE were not established.
- No anonymous write operation was demonstrated.
- No access-control entries or delegation settings were modified.

## 7. Recommended Follow-up

- Establish the origin and intended purpose of the explicit Anonymous Logon ACE.
- Determine which directory attributes are affected by its WriteProperty permission.
- Validate effective anonymous access through controlled, read-only tests.
- Review whether the entry should be restricted or removed after its purpose and dependencies are established.
- Continue periodic delegation inventory reviews.
- Monitor changes to delegation-related attributes and sensitive directory permissions.

Do not remove the Anonymous Logon entry or change delegation settings until the effective permissions, dependencies and operational impact have been validated and approved.

## 8. Assessment Status

**Result:** No unexpected delegation configuration identified in the collected inventory. An explicit inherited Anonymous Logon permission entry on the domain root and selected descendants requires further validation.

**Remediation:** Not performed.

**Evidence classification:** Delegation attributes and selected directory access-control entries inspected through read-only queries. Effective anonymous write access was not demonstrated.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
