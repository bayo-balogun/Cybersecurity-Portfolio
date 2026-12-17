# WSA-14 — Microsoft Defender Remediation

## Finding
Microsoft Defender Antivirus was operational, but several important protective capabilities had been disabled through Local Group Policy.

Initial assessment identified:
- Real-time protection disabled.
- Behavior monitoring disabled.
- IOAV protection disabled.
- Potentially Unwanted Application (PUA) protection configured in Audit mode.
- Cloud-delivered protection and related reporting settings were not optimally configured.

## Investigation
Local Group Policy was identified as the source of the disabled protection settings.

The relevant policy settings were changed to Not Configured. Group Policy was refreshed, and the Windows 11 training VM was restarted.

## Remediation
The following protections were restored:
- Real-time protection.
- Behavior monitoring.
- IOAV protection.
- Cloud-delivered protection.
- Tamper Protection.

PUA protection was changed from Audit mode to Enabled (Block).

The user retained prompt-based sample submission rather than enabling automatic sample submission.

## Verification
Post-remediation checks confirmed:

- Microsoft Defender Antivirus service enabled.
- Antivirus protection enabled.
- Real-time protection enabled.
- Behavior monitoring enabled.
- IOAV protection enabled.
- Tamper Protection enabled.
- PUA protection enabled.
- MAPS reporting configured for Advanced membership.
- Sample submission retained prompt-based consent.

## Outcome
**Remediated and verified.**

The previously disabled Defender protections were restored, and PUA protection was configured to block detected potentially unwanted applications.

## Limitations
Configuration checks confirm the reported protection settings but do not constitute a full malware-detection or prevention test.

No malware execution or destructive testing was performed.
