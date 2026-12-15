# Listening Services and Firewall Review

## Objective
Identify listening TCP and UDP services, review service status and inspect inbound firewall policy.

## Tools
- ss
- systemctl
- ufw

## Commands
| Command | Purpose |
|---|---|
| `sudo ss -lntp` | Displays listening TCP sockets and associated processes. |
| `sudo ss -lnup` | Displays listening or unconnected UDP sockets and associated processes. |
| `sudo ufw status verbose` | Displays firewall status, defaults and rules. |
| `systemctl is-active ssh apache2 avahi-daemon cups` | Checks whether the selected services are active. |

## Observations
- UFW was active.
- The default inbound policy was deny.
- The default outbound policy was allow.
- SSH listened on wildcard IPv4 and IPv6 addresses.
- SSH firewall rules allowed two specific source addresses. Those addresses are omitted from this public report.
- Apache listened on wildcard TCP port 80.
- No general inbound HTTP allow rule appeared in the displayed UFW rules.
- CUPS listened on loopback addresses.
- systemd-resolved DNS listeners were bound to loopback.
- Avahi had wildcard UDP listeners, including mDNS on port 5353.
- SSH, Apache, Avahi and CUPS were active.

## Interpretation
The firewall had a default-deny inbound policy with explicit SSH exceptions. A listening socket does not by itself establish external reachability; firewall policy and network path must also be considered.

Apache was listening, but the displayed firewall rules did not include a general inbound HTTP exception. CUPS was bound to loopback, reducing its network exposure.

Avahi's wildcard UDP listeners warrant a review of whether multicast DNS is required. Their presence alone does not prove a vulnerability.

## Security recommendations
1. Retain source-restricted SSH access where operationally practical.
2. Periodically verify that SSH allow rules still match approved administration sources.
3. Confirm whether Apache is required and whether HTTP should be exposed.
4. Disable or restrict unnecessary discovery services after checking dependencies.
5. Continue reviewing listening sockets alongside firewall policy rather than treating either as conclusive alone.

## Limitations
- Socket inspection identifies local listeners, not complete remote reachability.
- The assessment did not establish whether every service was exploitable.
- No vulnerability should be inferred solely from a service being active or listening.
