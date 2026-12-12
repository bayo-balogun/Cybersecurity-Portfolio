# SSH Security Investigation and Linux Firewall Hardening

## 1. Executive Summary

This project investigated SSH authentication security on an Ubuntu Linux server, reviewed the OpenSSH configuration, analysed authentication events, and implemented host-based firewall restrictions using Uncomplicated Firewall (UFW).

The investigation identified password-based SSH authentication as enabled and examined failed and successful login events. UFW was subsequently configured with a default-deny incoming policy, while SSH access was restricted to explicitly authorised IPv4 and IPv6 source addresses.

Validation confirmed that authorised SSH connectivity worked over both IPv4 and IPv6. Firewall logs also recorded and blocked repeated SSH connection attempts from a source outside the configured allowlist.

The exercise demonstrates practical Linux security administration, SSH configuration review, network connectivity testing, firewall hardening, and security log analysis.

## 2. Investigation Objectives

The objectives were to:

- Review the SSH service configuration and effective security settings.
- Investigate failed and successful SSH authentication events.
- Identify potential SSH security weaknesses and configuration risks.
- Configure UFW to restrict incoming network access.
- Limit SSH access to explicitly authorised source addresses.
- Validate IPv4 and IPv6 SSH connectivity.
- Examine firewall logs to verify blocked traffic.
- Document findings, remediation and lessons learned.

## 3. Laboratory Environment

| Component | Description |
|---|---|
| Target system | Ubuntu Linux 24.04 LTS |
| Testing system | Kali Linux |
| SSH service | OpenSSH |
| Firewall | UFW |
| Network analysis | Nmap, Netcat |
| System investigation | Linux command-line utilities |
| Evidence | Authentication logs, configuration output, firewall status and network test results |

All testing was conducted within an authorised personal laboratory environment.

## 4. SSH Configuration Review

The effective OpenSSH configuration was examined using:

`sudo sshd -T`

Key observations included:

- SSH listening on port 22.
- Password authentication enabled.
- Public-key authentication enabled.
- Maximum authentication attempts configured as six.
- Root password login prohibited, although public-key root login remained possible under the observed setting.
- X11 forwarding and TCP forwarding enabled.

### Security assessment

Password authentication increases exposure to password guessing and credential compromise if additional controls are insufficient.

The presence of forwarding options is not automatically a vulnerability. Their appropriateness depends on operational requirements and the server's intended role.

The configuration review identified areas for hardening but did not independently establish that the server had been compromised.

## 5. SSH Authentication Investigation

Authentication logs were examined to identify failed and successful login activity.

The investigation observed:

- A failed SSH password authentication attempt for the Ubuntu account.
- A subsequent successful password authentication from the same source address.
- The observed source address does not independently establish the identity of the user or device responsible for the authentication events.
- A session-open event following successful authentication.

### Analyst interpretation

A failed login followed by a successful login does not independently establish brute-force activity or account compromise.

Further investigation would require source attribution, authentication frequency, user confirmation, session activity and relevant endpoint or network evidence.

No compromise conclusion was made from these events alone.

## 6. Firewall Hardening

UFW was enabled and configured with the following policy:

- Default incoming traffic: DENY.
- Default outgoing traffic: ALLOW.
- Routed traffic: DISABLED.
- Logging: Enabled at low level.
- SSH: Allowed only from two explicitly authorised source addresses, one IPv4 and one IPv6.

The final configuration was verified using:

`sudo ufw status verbose`

The firewall configuration was also saved as investigation evidence.

## 7. Connectivity and Firewall Validation

### 7.1 Authorised IPv4 connectivity

Netcat was used to test SSH connectivity from the authorised Kali IPv4 address to the Ubuntu server.

Observed result:

`22/tcp open`

This confirmed successful TCP connectivity to the SSH service.

### 7.2 Authorised IPv6 connectivity

Nmap was used to test the Ubuntu SSH service over IPv6.

Command:

sudo nmap -6 -Pn -sS -p 22 --reason -e eth1 -S AUTHORIZED_KALI_IPV6 UBUNTU_SERVER_IPV6

Observed result:

`22/tcp open ssh syn-ack`

The SYN-ACK response confirmed that the SSH service was reachable over IPv6 from the authorised source.

### 7.3 Firewall block validation

UFW kernel logs were examined for blocked SSH traffic.

The investigation identified repeated TCP SYN attempts from a source address outside the configured SSH allowlist.

The relevant records contained:

- Firewall action: UFW BLOCK.
- Incoming interface: ens34.
- Protocol: TCP.
- Destination port: 22.
- Source address: A non-allowlisted IPv4 address.

Nine matching SSH block entries were identified in the captured log output.

### Validation conclusion

The evidence demonstrated that:

1. Authorised IPv4 SSH connectivity succeeded.
2. Authorised IPv6 SSH connectivity succeeded.
3. UFW recorded and blocked SSH connection attempts from a non-allowlisted source.

The identity of the non-allowlisted source was not established.

## 8. Findings and Recommendations

| Finding | Assessment | Recommendation |
|---|---|---|
| Password authentication enabled | Increased credential-attack exposure | Prefer SSH public-key authentication and disable password authentication where operationally appropriate. |
| SSH accessible over IPv4 and IPv6 | Both protocol paths require access control | Maintain and periodically review firewall rules for both protocols. |
| Forwarding options enabled | Requires operational review | Disable unnecessary forwarding features. |
| Default-deny incoming policy | Appropriate restrictive baseline | Maintain and review firewall configuration. |
| Source-specific SSH allowlist | Reduces unauthorised network exposure | Keep authorised source addresses current and remove obsolete entries. |
| Blocked SSH attempts recorded | Demonstrates firewall enforcement | Monitor logs and investigate unexpected sources. |

## 9. Evidence Collected

The investigation generated evidence covering:

- SSH effective configuration.
- Failed and successful authentication events.
- Network interfaces and routing information.
- UFW configuration and numbered rules.
- IPv4 and IPv6 connectivity tests.
- Firewall-blocked traffic.
- Firewall final validation.

Original evidence is retained privately. Only reviewed and sanitised evidence should be published in the public portfolio.

## 10. Limitations

- The investigation was performed in a controlled laboratory, not a production environment.
- Authentication observations do not establish account compromise.
- The identity of the non-allowlisted source was not verified.
- Firewall connectivity tests establish reachability from tested sources, not universal security.
- Password-authentication hardening was identified as a recommendation; it should not be reported as completed unless separately implemented and validated.

## 11. Lessons Learned

This investigation reinforced several important security principles:

1. A configuration setting is not automatically a vulnerability.
2. Failed authentication does not automatically indicate a successful attack.
3. IPv4 and IPv6 must both be considered when reviewing network exposure.
4. Firewall rules must be validated through actual traffic and logs.
5. A failed connection is not proof of firewall enforcement without supporting evidence.
6. Security conclusions should be based on observable evidence rather than assumptions.

## 12. Conclusion

The project successfully demonstrated an SSH security investigation and Linux firewall-hardening exercise.

OpenSSH configuration and authentication activity were reviewed, UFW was configured with restrictive incoming access, and authorised IPv4 and IPv6 connectivity was validated.

Firewall logs provided evidence that SSH attempts from a non-allowlisted source were blocked.

The project demonstrates practical experience with Linux administration, SSH security, Nmap, Netcat, UFW and security-event analysis.

## 13. Practical Skills Demonstrated

- Linux command-line administration.
- OpenSSH effective configuration analysis.
- SSH authentication log investigation.
- UFW firewall configuration and validation.
- IPv4 and IPv6 connectivity testing.
- Nmap service and port validation.
- Netcat connectivity testing.
- Firewall log analysis.
- Security evidence sanitisation.
- Technical security reporting and remediation recommendations.
