# AD Assessment 08 — Domain Controller Replication Review

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only topology and replication-metadata review

## 2. Objective

Establish the domain-controller topology, inspect replication relationships and review selected Active Directory replication metadata.

The assessment also considered the availability implications of operating a single-domain-controller environment.

## 3. Assessment Methods

The following read-only tools and commands were used:

- `Get-ADDomainController -Filter *`
- `repadmin /replsummary`
- `repadmin /showrepl`
- LDAP query for `nTDSConnection` objects.
- Inspection of the domain controller's NTDS Settings object.
- `repadmin /showobjmeta` against the domain naming-context root.
- Comparison of selected replication metadata values.

## 4. Verified Results

### Domain Controller Topology

The domain-controller inventory returned one domain controller.

The inspected controller:

- Held the Global Catalog role.
- Held all five FSMO roles.
- Belonged to the Default-First-Site-Name site.
- Was the only domain controller identified in the assessed domain.

No second domain controller was available in the inspected topology.

### Replication Summary

`repadmin /replsummary` returned no replication partner summary entries.

`repadmin /showrepl` showed the inspected domain controller without inbound replication partner entries.

This was consistent with the single-domain-controller topology.

The absence of replication partners was not interpreted as a replication failure.

### Replication Connection Objects

The LDAP query for `nTDSConnection` objects under the Configuration naming context returned no objects.

This was consistent with the absence of another domain controller requiring an inbound replication connection in the inspected environment.

### NTDS Settings Metadata

The NTDS Settings object was inspected.

Its object GUID and invocation ID were compared with the values reported by the domain-controller replication inspection.

The identifiers were consistent across the inspected results.

The NTDS Settings object also contained an options attribute. Its presence and value were recorded as metadata, without assigning an unsupported security interpretation.

### Domain-Object Replication Metadata

`repadmin /showobjmeta` was used to inspect metadata for the domain naming-context root.

The output contained metadata for 39 attributes.

Most inspected metadata entries originated from the same directory service agent, consistent with the single-controller topology.

The `nTSecurityDescriptor` attribute showed a recorded update on 17 March 2026.

The metadata established that the attribute had been updated, but did not identify the specific access-control entry changed or the actor responsible.

A separate `creationTime` metadata value converted to 18 December 2026 at approximately 02:37 local time.

Its semantic relationship to the conventional object-creation attributes was not established. It was therefore retained as an informational observation rather than classified as a security finding.

## 5. Assessment Interpretation

The inspected environment contained one domain controller, which also held the Global Catalog and all five FSMO roles.

The empty replication summary and absence of inbound replication partners were expected for this topology. They did not establish replication failure.

The principal architectural consideration is availability.

If the sole domain controller becomes unavailable, domain authentication, directory lookups, DNS-dependent services and other domain-controller functions may be disrupted.

The absence of another controller also means there is no second domain controller available to provide directory-service redundancy or receive replicated directory updates.

Replication metadata can establish attribute-version and originating-directory-service information. It does not necessarily identify the person or process responsible for a change.

The inspected metadata did not establish unauthorized directory modification.

## 6. Limitations

- Only one domain controller was present in the inspected environment.
- No multi-controller replication relationship could be tested.
- No replication convergence or recovery test was performed.
- The review did not establish backup completeness or recoverability.
- Replication metadata did not identify the actor responsible for the recorded security-descriptor update.
- No domain-controller topology, replication setting or directory object was changed.

## 7. Recommended Follow-up

Where availability and resilience requirements justify it:

- Deploy an additional domain controller.
- Validate DNS and Global Catalog redundancy.
- Establish regular system-state backups.
- Test Active Directory recovery procedures.
- Monitor domain-controller health and directory-service events.
- Review sensitive directory-object changes through appropriate auditing.
- Validate replication health after introducing additional controllers.

Any additional domain controller should be deployed through a planned and tested change process.

## 8. Assessment Status

**Result:** Single-domain-controller topology confirmed. No replication failure was established; the absence of replication partners was expected.

**Availability consideration:** The sole domain controller represents a single point of failure for the assessed domain.

**Remediation:** Not performed.

**Evidence classification:** Domain-controller inventory, replication commands, connection-object queries and selected replication metadata inspected through read-only methods.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
