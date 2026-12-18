# AD Assessment 05 — Kerberos Security Review

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only Kerberos configuration and event review

## 2. Objective

Assess Kerberos authentication activity, service principal name registration, supported ticket encryption types and relevant Kerberos policy settings.

The review also considered whether the collected evidence indicated obvious Kerberoasting exposure or weak encryption in observed ticket activity.

## 3. Assessment Methods

The following read-only methods were used:

- `Get-WinEvent` for Security events 4768 and 4769.
- `Get-ADUser` for user SPN inventory.
- `setspn -Q */*` for domain SPN discovery.
- `Get-ADComputer` and `Get-ADUser` for encryption-related attributes.
- `Get-ADDomain` for domain functional-level context.
- `secedit /export` for effective Kerberos policy values.
- Group Policy report and registry inspection for encryption-policy configuration.

The assessment distinguished configured encryption capabilities from encryption types observed in sampled Kerberos events.

## 4. Verified Results

### Kerberos Authentication Events

A sample of the latest 100 Security event 4768 records was examined.

Observed results:

- All 100 sampled records reported successful authentication (`Status=0x0`).
- Client IP was `::1` in the sampled records.
- Ticket encryption type was `0x12` (AES256).
- The account names represented the domain controller computer account and the built-in administrative account.

A sample of the latest 30 Security event 4769 records was also examined.

Observed results:

- All 30 sampled records reported successful service-ticket requests.
- Client IP was `::1` in the sampled records.
- Ticket encryption type was `0x12` (AES256).
- The service names included the domain controller computer account and `krbtgt`.

The `::1` address represents the IPv6 loopback interface.

### Service Principal Name Inventory

The user-account SPN review identified:

- The `krbtgt` account with the standard `kadmin/changepw` SPN.
- No ordinary user service account with an SPN in the inspected inventory.

The domain-wide SPN query identified the domain controller computer object with its expected infrastructure-related SPNs, including LDAP, DNS, HOST, RestrictedKrbHost and other standard domain-controller service registrations.

No unexpected ordinary user service account SPN was identified in the collected results.

### Supported Encryption Types

The domain controller computer account had the following attribute:

`msDS-SupportedEncryptionTypes = 28`

Decimal 28 corresponds to hexadecimal `0x1C`, representing the following encryption capability flags:

- `0x04` — RC4-HMAC
- `0x08` — AES128
- `0x10` — AES256

The inspected administrative account did not have an explicitly populated value for this attribute.

The `krbtgt` account had a value of zero.

An absent or zero attribute value must not be interpreted on its own as proof that Kerberos encryption is disabled. Windows defaults and effective configuration must also be considered.

### Kerberos Policy

The exported effective security policy showed:

| Setting | Observed value |
|---|---:|
| Maximum service ticket lifetime | 600 minutes |
| Maximum user ticket lifetime | 10 hours |
| Maximum user ticket renewal lifetime | 7 days |
| Maximum tolerance for computer clock synchronization | 5 minutes |

The inspected values were consistent with conventional Kerberos policy settings.

### Encryption-Policy Configuration

The reviewed Group Policy reports did not identify an explicit SupportedEncryptionTypes policy configuration.

The inspected Kerberos policy registry path did not contain the expected SupportedEncryptionTypes configuration value.

This did not establish that encryption was disabled or that RC4 was actively being used.

## 5. Assessment Interpretation

The sampled Kerberos authentication and service-ticket events used AES256 encryption and reported successful operations.

No RC4-encrypted ticket was observed in the examined event samples.

The domain controller computer account's supported-encryption attribute included RC4-HMAC capability alongside AES128 and AES256. This is a hardening consideration because RC4 is an older encryption type.

However, support for an encryption type does not prove that it was negotiated or used in the sampled ticket activity.

The SPN inventory did not identify an ordinary user service account presenting an obvious Kerberoasting target in the collected results.

No Kerberoasting activity or successful credential compromise was established by this assessment.

The samples were limited to selected recent event records. They cannot establish that all Kerberos activity was successful, that no RC4 tickets existed outside the sample, or that the domain was free of Kerberos-related security risks.

The absence of failure auditing for relevant Kerberos subcategories, documented separately in AD-04, limits visibility into failed authentication and service-ticket requests.

## 6. Limitations

- Event analysis was limited to the stated recent samples.
- The sampled client address was loopback; this does not represent all possible domain authentication paths.
- Supported encryption attributes do not independently establish the encryption negotiated for every ticket.
- The review did not perform Kerberoasting or credential extraction.
- No password hashes or ticket material were extracted.
- No encryption settings, accounts, SPNs or Kerberos policies were changed.

## 7. Recommended Follow-up

- Review RC4 compatibility requirements across the domain before restricting or disabling RC4.
- Inventory legacy applications and services that may depend on older Kerberos encryption types.
- Prefer AES encryption where supported and operationally validated.
- Review service accounts and SPNs periodically for unnecessary registrations.
- Ensure service-account passwords are appropriately strong and managed.
- Enable appropriate Kerberos failure auditing and monitor relevant authentication events.
- Validate encryption behavior after any approved policy changes.

Do not disable RC4 without first assessing compatibility and testing dependent services.

## 8. Assessment Status

**Result:** AES256 observed in sampled Kerberos events; RC4 capability identified in the domain controller computer account configuration.

**Kerberoasting assessment:** No obvious ordinary user service-account SPN target identified in the collected inventory. No Kerberoasting activity confirmed.

**Remediation:** Not performed.

**Evidence classification:** Selected Kerberos event records, SPN inventory, encryption-related attributes and effective policy values inspected through read-only queries.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
