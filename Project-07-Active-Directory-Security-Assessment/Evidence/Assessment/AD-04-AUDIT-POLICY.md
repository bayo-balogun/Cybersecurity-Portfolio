# AD Assessment 04 — Audit Policy and Event Logging

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only audit-policy and event-log review

## 2. Objective

Evaluate the domain controller's effective audit configuration, determine whether important authentication and directory activities are recorded, and review Security event-log capacity and selected credential-access events.

## 3. Assessment Methods

The following read-only tools and methods were used:

- `auditpol /get /category:*`
- `wevtutil gl Security`
- `Get-WinEvent -ListLog Security`
- `Get-WinEvent`
- `gpresult`
- `Get-GPOReport`
- Registry inspection of process-creation command-line policy.
- Review of selected Security event records, including 5379 and 4688.

The effective audit-policy output was distinguished from attempts to identify the originating Group Policy configuration.

## 4. Verified Results

### Authentication Auditing

The effective Advanced Audit Policy showed:

| Audit subcategory | Observed configuration |
|---|---|
| Credential Validation | Success |
| Kerberos Authentication Service | Success |
| Kerberos Service Ticket Operations | Success |
| Logon | Success and Failure |
| Logoff | Success |
| Account Lockout | Success |
| Special Logon | Success |
| Other Account Logon Events | No Auditing |

Failure auditing was not enabled for Credential Validation, Kerberos Authentication Service or Kerberos Service Ticket Operations.

### Account Management and Directory Services

The following settings were observed:

| Audit subcategory | Observed configuration |
|---|---|
| User Account Management | Success |
| Security Group Management | Success |
| Computer Account Management | Success |
| Distribution Group Management | No Auditing |
| Application Group Management | No Auditing |
| Directory Service Access | Success |
| Directory Service Changes | No Auditing |
| Directory Service Replication | No Auditing |
| Detailed Directory Service Replication | No Auditing |

Security Group Management success auditing was enabled. This is relevant to recording successful security-group membership changes.

The separate Logon/Logoff Group Membership subcategory was set to No Auditing. That subcategory concerns group-membership information associated with logon tokens; it must not be confused with Account Management Security Group Management auditing.

Directory Service Access was enabled for Success. Actual object-access events also depend on suitable auditing SACLs on the relevant directory objects.

### Process Auditing

The effective Process Creation audit subcategory was set to No Auditing.

Process Termination auditing was also set to No Auditing.

The registry value controlling inclusion of command lines in process-creation events was not present.

Attempts to identify the originating policy through the available Group Policy reports did not establish a definitive source for the effective Process Creation setting.

### Security Event Log

The Security event log was enabled.

Observed configuration and state:

- Maximum log size: 128 MiB.
- Retention: Circular overwrite of older events.
- Automatic backup: Disabled.
- Records present at inspection: 48,256.
- Oldest retained event: 14 March 2026.
- Newest retained event: 18 December 2026.
- Actual file size: approximately 37.07 MiB.
- Approximate capacity utilization: 29%.

The observed log contained approximately nine months of retained history.

The current utilization did not establish that the configured capacity was inadequate or that the log was under capacity pressure.

Automatic backup was not configured in the inspected Security log settings. The existence or absence of separate centralized collection or archival was not established.

### Credential Manager Event 5379

A review of the latest 5,000 Security events identified 397 occurrences of event 5379.

The five most recent reviewed events:

- Occurred within approximately one second of one another.
- Used the Local System security context.
- Identified the domain controller computer account.
- Recorded the operation as Enumerate Credentials.

These records indicate Credential Manager credential enumeration in a SYSTEM context.

The events did not identify the responsible process or establish that credentials were extracted, exposed or misused.

The event count represents the inspected sample of the latest 5,000 events, not the complete Security log.

## 5. Assessment Interpretation

The domain controller records successful authentication activity and selected successful account-management operations.

The absence of failure auditing for important Kerberos and credential-validation subcategories limits visibility into failed authentication attempts and can make password-guessing investigations more difficult.

Directory Service Changes auditing was disabled. This reduces the availability of events that could document directory-object modifications, including relevant changes to users, groups and directory attributes.

Directory Service Access success auditing was enabled, but meaningful object-access coverage depends on the presence of appropriate SACLs.

Process Creation and Process Termination auditing were disabled. This limits the event-based visibility available for reconstructing process execution and termination activity on the domain controller.

The Security log's circular retention behavior is not inherently a security defect. Current utilization did not demonstrate a capacity problem. However, automatic backup was disabled in the inspected configuration, and centralized retention arrangements remain unverified.

The reviewed event 5379 records warrant contextual interpretation rather than an incident conclusion. SYSTEM-context credential enumeration alone is not proof of credential theft or compromise.

## 6. Limitations

- Audit-policy inspection reflects the effective configuration at the time of assessment.
- The originating policy for Process Creation auditing was not conclusively identified.
- Directory Service Access event coverage depends on object-specific SACL configuration.
- Centralized event collection and archival were not verified.
- Event 5379 records did not identify the responsible process.
- Event counts were based on a limited recent sample where stated.
- No audit settings, event-log settings or registry values were changed.

## 7. Recommended Follow-up

- Enable appropriate failure auditing for Credential Validation and Kerberos authentication and service-ticket operations.
- Evaluate Directory Service Changes auditing and configure suitable SACLs for sensitive directory objects.
- Enable Process Creation auditing on the domain controller where operationally appropriate.
- Evaluate Process Termination auditing based on investigation requirements.
- Consider command-line process auditing only after assessing the sensitivity of command-line data and its collection implications.
- Establish and test centralized event collection or protected archival.
- Monitor Security log utilization and retention against investigation and compliance requirements.
- Correlate Credential Manager events with process, service and other endpoint telemetry before drawing incident conclusions.

Any audit-policy changes should be tested, approved and verified to ensure the resulting event volume and retention are manageable.

## 8. Assessment Status

**Result:** Multiple authentication, directory-change and process-auditing visibility gaps confirmed.

**Remediation:** Not performed.

**Evidence classification:** Effective audit-policy settings, event-log configuration and selected event records inspected through read-only system queries.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
