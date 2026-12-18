# Active Directory Security Assessment — Remediation Plan

## 1. Purpose

This document defines recommended remediation and improvement actions arising from Project 07 — Active Directory Security Assessment.

The plan translates the findings register into practical actions, identifies dependencies and describes how future remediation should be verified.

This document is a proposed plan. No remediation actions were performed during the assessment.

## 2. Remediation Principles

All future changes should follow these principles:

1. Validate the finding and its operational context before making changes.
2. Identify application, service and authentication dependencies.
3. Obtain authorization and establish a change window.
4. Capture a suitable backup or recovery point before material changes.
5. Apply changes in a controlled sequence.
6. Verify the effective configuration after implementation.
7. Monitor for service disruption and unexpected security events.
8. Retain evidence of the approved change and its verification.

Changes to Active Directory policy, directory permissions, authentication and domain-controller services must not be treated as isolated configuration edits.

## 3. Remediation Priority Summary

| Finding | Subject | Recommended priority | Current status |
|---|---|---|---|
| AD-01 | Weak domain password and account-lockout policy | High | Open |
| AD-02 | LDAP signing not required | High | Open |
| AD-03 | Authentication failure auditing gaps | Medium | Open |
| AD-04 | Directory Service Changes auditing disabled | Medium | Open |
| AD-05 | Process Creation auditing disabled | Medium | Open |
| AD-06 | Inherited Anonymous Logon permissions | Investigation first | Validation required |
| AD-07 | Limited anonymous LDAP information disclosure | Medium | Open |
| AD-08 | Single-domain-controller architecture | Availability improvement | Open |
| AD-09 | RC4 encryption capability present | Hardening improvement | Open |
| AD-10 | Privileged training-account membership | Contextual review | Validation required |

Priorities are assessment recommendations, not calculated CVSS scores. They should be reviewed against business impact, exposure, compensating controls and operational dependencies before implementation.

## 4. Detailed Remediation Actions

### AD-01 — Weak Domain Password and Account-Lockout Policy

**Objective:** Establish a stronger domain authentication policy.

Recommended actions:

- Set a risk-appropriate minimum password length.
- Introduce appropriate password screening and compromised-password controls.
- Review account-lockout or alternative smart-lockout protections.
- Consider password history requirements.
- Review privileged-account authentication and multifactor authentication options.
- Review service-account credential management.

**Dependencies and cautions:**

- Assess application and service-account dependencies.
- Avoid lockout thresholds that create unnecessary denial-of-service opportunities.
- Test policy changes against representative accounts before broad deployment.

**Verification:**

- Re-query the default domain password policy.
- Check resultant password policies for representative accounts.
- Confirm the effective settings match the approved policy.
- Review authentication and account-lockout events after implementation.

### AD-02 — LDAP Signing Not Required

**Objective:** Require appropriately protected LDAP communication.

Recommended actions:

- Inventory LDAP clients and applications.
- Review Directory Service events and client dependencies.
- Identify clients using unsigned SASL binds or simple binds over unprotected connections.
- Plan LDAP signing enforcement through an approved Group Policy or equivalent configuration.
- Validate application compatibility before enforcement.

**Dependencies and cautions:**

- Legacy applications and devices may depend on existing LDAP behavior.
- Test compatibility before enforcing signing.
- Coordinate changes with application owners.

**Verification:**

- Inspect the effective LDAP server signing configuration.
- Confirm the approved setting requires signing.
- Review Directory Service events for connection problems.
- Test representative LDAP-dependent applications and authentication workflows.

### AD-03 — Authentication Failure Auditing Gaps

**Objective:** Improve detection and investigation of failed authentication activity.

Recommended actions:

- Enable appropriate failure auditing for Credential Validation.
- Enable appropriate failure auditing for Kerberos Authentication Service.
- Enable appropriate failure auditing for Kerberos Service Ticket Operations.
- Review event collection and alerting for relevant authentication failures.

**Dependencies and cautions:**

- Assess event volume and retention capacity.
- Establish suitable monitoring thresholds to reduce false positives.
- Ensure event collection preserves relevant account, source and status information.

**Verification:**

- Re-run `auditpol /get /category:*`.
- Confirm the approved failure-auditing settings are effective.
- Perform controlled authentication tests using approved test accounts.
- Verify the expected failure events are generated and collected.

### AD-04 — Directory Service Changes Auditing Disabled

**Objective:** Improve visibility into Active Directory object and attribute modifications.

Recommended actions:

- Evaluate and enable appropriate Directory Service Changes auditing.
- Identify sensitive directory objects requiring monitoring.
- Configure suitable SACLs for the objects and changes of interest.
- Forward relevant events to a protected collection platform.

**Dependencies and cautions:**

- Event generation depends on suitable object-level auditing configuration.
- Avoid indiscriminate SACL deployment that creates excessive event volume.
- Protect collected security logs against unauthorized modification or deletion.

**Verification:**

- Confirm the effective Directory Service Changes audit setting.
- Validate SACL coverage for selected sensitive objects.
- Perform an approved test modification in a controlled environment.
- Confirm the expected directory-change event is generated and collected.

### AD-05 — Process Creation Auditing Disabled

**Objective:** Improve visibility into process execution on the domain controller.

Recommended actions:

- Enable Process Creation auditing where operationally appropriate.
- Evaluate Process Termination auditing based on investigation requirements.
- Consider command-line inclusion in process-creation events after reviewing data sensitivity.
- Establish appropriate event forwarding and retention.

**Dependencies and cautions:**

- Estimate event volume before enabling collection.
- Command-line arguments may contain sensitive information.
- Investigate the effective policy source and document the approved configuration.

**Verification:**

- Re-run `auditpol` for Process Creation and Process Termination.
- Confirm the intended effective policy.
- Generate an approved test process event.
- Verify that expected events are recorded and forwarded.

### AD-06 — Inherited Anonymous Logon Permissions

**Objective:** Determine the effective scope and business justification of the explicit Anonymous Logon ACE.

Recommended actions:

- Identify the ACE's origin and intended purpose.
- Determine the directory attributes affected by its WriteProperty permission.
- Validate effective anonymous access through controlled read-only tests.
- Review the entry's inheritance scope and affected descendants.
- Decide whether the permission should be restricted or removed after impact analysis.

**Dependencies and cautions:**

- Do not assume WriteProperty grants unrestricted directory control.
- Do not treat GenericExecute as GenericAll.
- Review application and directory-service dependencies before modifying the entry.
- Obtain authorization before changing the domain-root security descriptor.

**Verification:**

- Compare the relevant access-control entries before and after an approved change.
- Re-test anonymous access to the affected objects and attributes.
- Confirm legitimate directory operations remain functional.
- Retain the approved change record and verification evidence.

### AD-07 — Limited Anonymous LDAP Information Disclosure

**Objective:** Reduce unnecessary anonymous LDAP information disclosure.

Recommended actions:

- Determine whether anonymous LDAP binding is required by legitimate applications.
- Review the information returned by anonymous RootDSE and domain-root queries.
- Restrict unnecessary anonymous access while preserving required directory functionality.
- Review relevant LDAP and directory permissions.

**Dependencies and cautions:**

- Anonymous binding acceptance does not automatically mean broad directory access.
- Test legitimate application dependencies before restricting anonymous access.
- Coordinate any permission changes with the LDAP signing workstream.

**Verification:**

- Repeat the controlled anonymous bind and search tests.
- Confirm that only approved information is exposed.
- Repeat authenticated control tests to ensure legitimate directory access remains functional.
- Review application and directory-service logs after changes.

### AD-08 — Single-Domain-Controller Architecture

**Objective:** Improve Active Directory availability and recoverability.

Recommended actions:

- Assess the need for an additional domain controller.
- Plan appropriate DNS and Global Catalog redundancy.
- Establish regular system-state backups.
- Document and test Active Directory recovery procedures.
- Monitor domain-controller health.

**Dependencies and cautions:**

- Additional infrastructure requires capacity, licensing and operational planning.
- A second domain controller must be deployed and validated through an approved process.
- Backup availability alone does not prove successful recovery.

**Verification:**

- Confirm both domain controllers are healthy.
- Verify replication convergence and partner status.
- Validate DNS and authentication across the environment.
- Perform an approved recovery exercise.

### AD-09 — RC4 Encryption Capability Present

**Objective:** Reduce reliance on legacy Kerberos encryption where compatibility permits.

Recommended actions:

- Inventory legacy applications and service dependencies.
- Review Kerberos encryption requirements across the domain.
- Prefer AES encryption where supported.
- Develop a controlled plan to restrict RC4 only after compatibility testing.
- Monitor Kerberos events for encryption types in actual use.

**Dependencies and cautions:**

- Supported-encryption attributes do not independently prove which encryption type is negotiated.
- Do not disable RC4 solely because the capability flag is present.
- Validate service-account and application compatibility before changes.

**Verification:**

- Inspect relevant encryption configuration after approved changes.
- Review representative Kerberos ticket events.
- Confirm expected services continue to authenticate successfully.
- Investigate unexpected legacy encryption use.

### AD-10 — Privileged Training-Account Membership

**Objective:** Confirm that privileged account assignments remain justified and appropriately controlled.

Recommended actions:

- Document the purpose and owner of each training account.
- Confirm the operational requirements of the vulnerability-scanning account.
- Review whether the scanner account requires Builtin Administrators membership.
- Assess whether a more restricted scanner role is technically sufficient.
- Review training-account password settings and lifecycle.
- Periodically review privileged membership.

**Dependencies and cautions:**

- The accounts were confirmed as legitimate training or scanning accounts.
- Historical scanner configuration and target scope could not be reconstructed.
- Do not disable accounts or remove memberships solely because they appeared in the assessment.
- Validate scanner functionality and permissions before any approved privilege reduction.

**Verification:**

- Confirm account purpose and ownership.
- Review direct and nested group membership.
- Perform an approved scanner test using the intended permissions.
- Confirm that required assessment functions continue to work after any approved privilege adjustment.

## 5. Recommended Implementation Sequence

The following sequence is proposed, subject to approval and operational validation.

| Phase | Workstream | Main objective |
|---|---|---|
| 1 | AD-06 and AD-10 validation | Establish permission and account requirements before changing privileges or ACLs |
| 2 | AD-01 | Strengthen domain password and lockout policy |
| 3 | AD-02 and AD-07 | Improve LDAP protection and reduce unnecessary anonymous disclosure |
| 4 | AD-03, AD-04 and AD-05 | Improve authentication, directory-change and process visibility |
| 5 | AD-09 | Assess and reduce legacy Kerberos encryption dependencies |
| 6 | AD-08 | Plan and validate domain-controller redundancy and recovery |

This sequence prioritizes validation before potentially disruptive changes and separates authentication hardening from monitoring improvements.

## 6. Change Control and Recovery Requirements

Before implementing any recommendation:

- Obtain explicit authorization.
- Record the current effective configuration.
- Identify affected systems, applications and service accounts.
- Establish a rollback procedure.
- Confirm backup and recovery readiness.
- Define success and failure criteria.
- Schedule an appropriate change window.

After implementation:

- Verify the effective configuration rather than relying only on the policy editor.
- Test authentication, directory access, DNS and dependent services.
- Review relevant event logs.
- Document deviations and residual risks.
- Retain change and verification evidence.

## 7. Remediation Tracking

All ten findings remain open or pending validation.

No remediation was performed during Project 07.

The recommended actions are proposals for a future authorized hardening exercise. Completion should be recorded only after implementation and verification evidence has been reviewed.

## 8. Assessment Status

**Plan status:** Proposed; awaiting authorization.

**Implementation status:** Not started.

**Remediation performed during assessment:** None.

**Change boundary:** The assessment remained read-only. No Active Directory accounts, groups, permissions, authentication settings, audit settings, domain-controller roles or replication settings were modified.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
