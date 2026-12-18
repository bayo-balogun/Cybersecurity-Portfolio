# AD Assessment 02 — Privileged Access Review

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only privilege and group-membership review

## 2. Objective

Identify membership of selected privileged Active Directory groups, review relevant account properties, and assess whether observed privilege assignments warrant further investigation.

## 3. Assessment Methods

The following read-only methods were used:

- Active Directory PowerShell module.
- `Get-ADGroup`
- `Get-ADGroupMember`
- `Get-ADUser`
- `Get-ADPrincipalGroupMembership`
- LDAP-backed direct group-membership inspection.
- Account-property and group-SID inspection.

The review distinguished direct membership from nested membership.

## 4. Verified Results

### Privileged Group Membership

The inspected groups included:

- Domain Admins.
- Enterprise Admins.
- Schema Admins.
- Builtin Administrators.
- Account Operators.
- Server Operators.
- Backup Operators.
- DnsAdmins.

The BUILTIN-ADMIN account was the sole direct member returned for Domain Admins, Enterprise Admins and Schema Admins.

The Builtin Administrators group had seven direct members:

- SCANNER-ACCOUNT.
- TRAINING-USER-01.
- TRAINING-USER-02.
- TRAINING-USER-03.
- Domain Admins.
- Enterprise Admins.
- BUILTIN-ADMIN.

The inspected Account Operators, Server Operators, Backup Operators and DnsAdmins groups had no direct members.

### Training and Scanner Accounts

Four individual accounts in Builtin Administrators were reviewed.

The environment owner confirmed that:

- Three accounts were legitimate CEH training accounts.
- The scanner account was created for authenticated vulnerability scanning.

The scanner account's direct group-membership inspection returned Domain Users and Builtin Administrators.

The historical reason for assigning administrative privileges to the scanner account could not be reconstructed.

### Account Properties

Account-property inspection included:

- Enabled state.
- Account creation date.
- Password-last-set information.
- Password expiration configuration.
- `adminCount`.
- Service Principal Names.

The reviewed training and scanner accounts were enabled.

Some training accounts had PasswordNeverExpires configured as True.

The scanner account had PasswordNeverExpires configured as False.

The inspected accounts had `adminCount=1`. This is consistent with an AdminSDHolder-protected administrative account context, but does not by itself establish malicious activity or prove the account's current protection state.

No Service Principal Names were identified on the reviewed individual training or scanner accounts.

## 5. Assessment Interpretation

Membership of Builtin Administrators grants substantial administrative privileges on the domain controller.

This group is distinct from Domain Admins, Enterprise Admins and Schema Admins. Its membership must therefore be evaluated in the context of the specific target and group nesting.

The four individual accounts were confirmed as legitimate training or vulnerability-scanning accounts. Their presence must not be characterized as unauthorized solely because of their group membership.

Nevertheless, administrative access should be limited to the privileges required by each account's intended purpose.

The original OpenVAS deployment and historical scan configuration were unavailable for inspection. Consequently, the exact scan targets and original justification for the scanner account's administrative privileges could not be established.

Blank LastLogonDate or last-logon metadata must not be interpreted as conclusive proof that an account was never used.

## 6. Limitations

- Historical scanner deployment configuration was not recovered.
- Original authenticated scan targets could not be established.
- The necessity of each individual administrative assignment was not independently validated.
- Account membership does not establish actual use of privileges.
- No account was disabled, removed or modified.
- No group membership was changed.

## 7. Recommended Follow-up

- Document the intended purpose and owner of each privileged account.
- Validate whether administrative privileges are necessary for each account.
- Review whether scanner authentication can operate with a more restricted role.
- Review password expiration settings for training accounts.
- Maintain separate named accounts for administrative and ordinary activities where practical.
- Periodically review privileged group membership.

Do not remove or disable legitimate training or scanner accounts solely on the basis of this assessment.

## 8. Assessment Status

**Result:** Privileged group membership and selected account properties documented.

**Remediation:** Not performed.

**Evidence classification:** Direct membership and account configuration observations, with privilege necessity requiring contextual validation.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
