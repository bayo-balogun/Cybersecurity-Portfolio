# WSA-12 — Windows Firewall Remediation

## Finding
All three Windows Defender Firewall profiles (Domain, Private and Public) were initially disabled. Consequently, the configured default inbound-block policy was not being enforced.

## Remediation
Enabled all three firewall profiles using:

`Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True`

## Verification
The effective firewall configuration was checked using:

`Get-NetFirewallProfile -PolicyStore ActiveStore`

Verified results:
- Domain profile: Enabled
- Private profile: Enabled
- Public profile: Enabled
- Default inbound action: Block
- Default outbound action: Allow

## Connectivity Validation
Successfully tested connectivity from the Windows 11 training VM to:
- NAT gateway: private laboratory gateway
- VMware private host interface: private hypervisor interface

Both tests succeeded.

## Outcome
**Remediated and verified.**

All three firewall profiles are enabled, with inbound traffic blocked by default and outbound traffic allowed by default.

## Limitations
Connectivity tests verified reachability to the two specified gateway interfaces only. They do not establish that every lab service or VM remains reachable.
