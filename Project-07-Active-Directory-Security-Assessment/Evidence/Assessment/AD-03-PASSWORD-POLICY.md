# AD Assessment 03 — Domain Password Policy

## 1. Assessment Information

- Assessment date: 18 December 2026
- Platform: Windows Server 2022 Standard
- Target role: Active Directory domain controller
- Assessment type: Read-only password-policy assessment

## 2. Objective

Evaluate the effective default domain password and account-lockout policy, identify applicable fine-grained password policies, and assess the resulting authentication security implications.

## 3. Assessment Methods

The following read-only commands were used:

- `Get-ADDefaultDomainPasswordPolicy`
- `Get-ADFineGrainedPasswordPolicy -Filter *`
- `Get-ADUserResultantPasswordPolicy`
- `secedit /export`
- Inspection of the effective domain security policy.

The resultant password policy was checked for selected domain accounts to determine whether fine-grained password policies applied.

## 4. Verified Results

### Default Domain Password Policy

| Setting | Observed value |
|---|---:|
| Minimum password length | 0 characters |
| Password complexity | Disabled |
| Password history | 0 remembered passwords |
| Maximum password age | Unlimited |
| Minimum password age | 0 days |
| Account lockout threshold | 0 invalid attempts |
| Lockout duration | 10 minutes |
| Lockout observation window | 10 minutes |
| Reversible password encryption | Disabled |

### Fine-Grained Password Policies

No fine-grained password policies were returned by the domain query.

Resultant-policy checks for the selected accounts returned no fine-grained policy object. Those accounts therefore used the default domain password policy.

### Effective Security Policy

The exported effective security policy contained corresponding values:

- `MinimumPasswordLength = 0`
- `PasswordComplexity = 0`
- `PasswordHistorySize = 0`
- `MaximumPasswordAge = -1`
- `LockoutBadCount = 0`
- `ClearTextPassword = 0`

The exported policy corroborated the observed weak password and lockout configuration.

## 5. Assessment Interpretation

The domain policy permits passwords without a configured minimum length and does not enforce password complexity or password history.

The lockout threshold of zero means account lockout is disabled by this policy. The configured lockout duration and observation window do not provide an effective lockout threshold when lockout is disabled.

Unlimited password age means the domain policy does not require periodic password expiration. This should be assessed in context: modern password guidance does not recommend arbitrary frequent password changes as a substitute for strong authentication, compromised-password detection and appropriate credential lifecycle controls.

A minimum password age of zero permits immediate password changes. This is a secondary policy weakness rather than the primary risk identified in this assessment.

Reversible password encryption was disabled, which is a positive configuration observation.

The combined absence of minimum length, complexity, password history and account lockout creates a weak password-policy baseline and increases exposure to password guessing and reuse-related risks.

## 6. Limitations

- The assessment examined the domain default policy and selected resultant-policy checks.
- It did not establish the strength or reuse history of individual passwords.
- It did not perform password spraying, brute-force testing or credential attacks.
- It did not establish whether external identity controls provide additional protections.
- No password or account policy was changed.

## 7. Recommended Follow-up

- Establish a risk-appropriate minimum password length.
- Review current password guidance and implement appropriate password screening.
- Evaluate account-lockout or alternative smart-lockout protections against operational and denial-of-service risks.
- Introduce password history where appropriate.
- Review privileged-account authentication and consider phishing-resistant multifactor authentication.
- Review service-account credential management and rotation requirements.
- Validate resultant policies for relevant users and groups after any future policy changes.

Any policy change should be tested and approved before implementation to avoid disrupting legitimate authentication and service operations.

## 8. Assessment Status

**Result:** Weak default domain password and account-lockout policy confirmed.

**Remediation:** Not performed.

**Evidence classification:** Configuration values verified through Active Directory policy queries and effective security-policy export.

---

*Cybersecurity Portfolio | Penetration Testing, Ethical Hacking and Cloud Security*
