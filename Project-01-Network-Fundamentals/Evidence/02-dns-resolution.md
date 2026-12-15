# DNS Resolution Investigation

## Objective
Examine DNS resolution, configured resolvers and DNS traffic.

## Tools
- dig
- nslookup
- resolvectl
- tcpdump

## Commands
| Command | Purpose |
|---|---|
| `dig example.com` | Queries DNS for the default record type, normally A. |
| `dig example.com AAAA` | Queries for IPv6 address records. |
| `nslookup example.com` | Performs a DNS lookup using the configured resolver. |
| `resolvectl status` | Displays systemd-resolved configuration and DNS settings. |
| `dig @<DNS-server> example.com A` | Sends a DNS query to a specified resolver. |
| `dig +tcp @<DNS-server> example.com A` | Performs the DNS query over TCP. |

## Observations
- DNS A and AAAA queries returned successful responses.
- The local systemd-resolved stub was listening on loopback.
- DNS configuration was present on both network interfaces.
- Packet inspection observed DNS traffic using UDP and TCP.
- Direct UDP and TCP DNS queries to the specified resolver succeeded.

## Interpretation
The host successfully resolved domain names over IPv4 and IPv6. DNS traffic was observed using both UDP and TCP.

DNS over TCP is a valid DNS transport. The explicit TCP test demonstrated that the resolver supported the tested query over TCP.

## Security considerations
- Review whether configured DNS resolvers are trusted and appropriate for the environment.
- Consider DNSSEC validation where supported by the resolver architecture.
- DNSSEC being disabled or unsupported in the observed configuration is not proof of DNS manipulation.
- Multiple configured DNS paths should be understood before making resolver-policy changes.

## Limitations
The tests establish successful resolution during the assessment. They do not prove that every DNS response was authentic or that all DNS traffic follows one resolver path.
