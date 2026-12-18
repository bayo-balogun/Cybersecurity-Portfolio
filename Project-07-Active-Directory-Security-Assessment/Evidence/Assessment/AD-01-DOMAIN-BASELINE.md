# AD Assessment 01 — Domain Baseline

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only configuration assessment
- Domain identifier: [LAB-DOMAIN]
- Host identifier: DC-01

## 2. Objective

Establish the Active Directory domain and forest configuration, identify domain-controller roles, and document the baseline services and functional levels.

## 3. Assessment Methods

The following read-only commands and inspections were performed:

- `hostname`
- `Get-CimInstance Win32_OperatingSystem`
- `Get-CimInstance Win32_ComputerSystem`
- `Get-Service NTDS,DNS,Netlogon,KDC`
- `Get-ADDomain`
- `Get-ADForest`
- `Get-ADDomainController -Filter *`

## 4. Verified Results

### Domain Controller

- Operating system: Windows Server 2022 Standard.
- Build: 20348.
- Domain membership: Confirmed.
- Domain-controller role: Confirmed.
- Domain services examined were running:
  - Active Directory Domain Services (NTDS).
  - DNS Server.
  - Netlogon.
  - Kerberos Key Distribution Center (KDC).

### Domain and Forest

- One Active Directory domain was identified.
- One forest was identified.
- Domain functional level: Windows Server 2016.
- Forest functional level: Windows Server 2016.
- The domain controller was also the forest Global Catalog.

### FSMO Roles

The inspected domain controller held all five Flexible Single Master Operations roles:

1. Schema Master.
2. Domain Naming Master.
3. RID Master.
4. PDC Emulator.
5. Infrastructure Master.

## 5. Assessment Interpretation

The environment operates as a single-domain, single-domain-controller Active Directory forest.

The domain controller provides the directory, DNS and Kerberos services examined during this assessment.

Consolidation of all five FSMO roles on one domain controller is consistent with the observed single-controller topology. It is not independently classified as a configuration vulnerability.

The absence of a second domain controller creates an availability and recovery consideration. A failure of the sole controller could affect domain authentication and directory services.

## 6. Limitations

- Assessment was limited to the designated training environment.
- No additional domain controller was available for comparison.
- No production environment was assessed.
- No domain or forest configuration was changed.
- Service status checks establish the observed service state, not complete service health or resilience.

## 7. Recommended Follow-up

Where higher availability is required, consider:

- Deploying an additional domain controller.
- Establishing and testing system-state backups.
- Documenting Active Directory recovery procedures.
- Reviewing DNS and authentication dependencies.

These are recommendations only. No changes were made during this assessment.

## 8. Assessment Status

**Result:** Baseline established.

**Remediation:** Not performed.

**Evidence classification:** Configuration observations verified through read-only system and Active Directory queries.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
