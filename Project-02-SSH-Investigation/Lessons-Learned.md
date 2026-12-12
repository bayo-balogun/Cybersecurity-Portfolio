# Lessons Learned — SSH Security Investigation

## 1. Understanding SSH Security

SSH provides remote administrative access, but its security depends on authentication controls, configuration, network exposure and monitoring.

Enabling SSH does not automatically make a system insecure. The important questions are who can connect, how they authenticate and what access they receive.

## 2. Authentication Event Analysis

The investigation identified failed password authentication followed by a successful login.

**Key lesson:** A failed login followed by a successful login does not independently prove brute-force activity or account compromise.

Analysts should correlate authentication events with source information, event frequency, user activity and endpoint evidence before reaching conclusions.

## 3. Effective Configuration Review

The OpenSSH configuration showed password authentication enabled, public-key authentication enabled and several forwarding options active.

**Key lesson:** Configuration settings must be evaluated in context. A setting is not automatically a vulnerability simply because it is enabled.

## 4. Firewall Hardening

UFW was configured with:
- Default-deny incoming traffic.
- Default-allow outgoing traffic.
- SSH access restricted to authorised IPv4 and IPv6 sources.
- Firewall logging enabled.

**Key lesson:** Restricting administrative services to approved sources reduces unnecessary network exposure.

## 5. IPv4 and IPv6 Validation

The investigation validated SSH connectivity over both IPv4 and IPv6.

**Key lesson:** IPv6 must not be overlooked during firewall configuration and security testing. IPv4 controls alone do not establish that IPv6 exposure is properly restricted.

## 6. Firewall Log Analysis

Nine SSH-related TCP SYN records from a non-allowlisted source were identified as blocked by UFW.

**Key lesson:** A blocked connection supported by firewall logs provides stronger evidence of enforcement than a connection failure alone.

The source identity was not established, so no attribution was made.

## 7. Evidence-Based Reporting

The investigation used configuration output, authentication events, connectivity tests and firewall logs to support its conclusions.

**Key lesson:** Security reports must distinguish observed facts, analyst interpretation, recommendations and unknowns.

## 8. Skills Practised

- Linux command-line investigation.
- OpenSSH configuration analysis.
- SSH authentication log analysis.
- UFW firewall administration.
- IPv4 and IPv6 connectivity testing.
- Nmap and Netcat.
- Firewall event analysis.
- Technical documentation and evidence handling.

## 9. Future Improvements

- Configure SSH public-key authentication and assess whether password authentication can be disabled safely.
- Review and disable unnecessary forwarding options.
- Improve authentication monitoring and alerting.
- Periodically review firewall allowlist entries.
- Expand testing to include additional SSH security controls.

## Final Reflection

This project reinforced that cybersecurity is not simply about running tools or identifying suspicious events. It is about understanding system behaviour, validating security controls, preserving evidence and making conclusions that the available evidence can support.
