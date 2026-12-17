# WSA-13 — Inbound HTTP Firewall Rule Remediation

## Finding
An enabled Windows Defender Firewall rule permitted inbound HTTP traffic over TCP port 80.

The rule was configured for all network profiles and allowed inbound connections.

## Remediation
Disabled the specific inbound HTTP firewall rule on the Windows 11 training VM.

The rule was identified by its internal name:

`IIS-WebServerRole-HTTP-In-TCP`

The remediation command was:

`Set-NetFirewallRule -Name "IIS-WebServerRole-HTTP-In-TCP" -Enabled False`

## Verification
The firewall rule was queried after remediation.

Verified configuration:
- Rule enabled: False
- Direction: Inbound
- Action: Allow
- Profile: Any

The rule is disabled, so its Allow action is no longer active.

## Scope Preservation
- IIS remains installed.
- IIS services were not uninstalled.
- The FTP service was not modified.
- The Moviescope training website remains hosted on the separate Windows Server 2019 VM.

## Outcome
**Remediated and verified.**

The unnecessary inbound HTTP firewall allowance was disabled on the Windows 11 training VM.

## Limitations
This remediation disables the identified firewall rule only. It does not establish that all HTTP-related rules or other network exposure have been eliminated.
