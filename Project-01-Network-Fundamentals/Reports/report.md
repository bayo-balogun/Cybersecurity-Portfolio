# Project 01 — Network Fundamentals and Protocol Analysis

## 1. Executive Summary

This assessment examined a Linux host's network configuration, routing, connectivity, DNS resolution, packet exchanges, listening services and host firewall policy.

The host demonstrated successful local and external connectivity. DNS resolution succeeded over IPv4 and IPv6. Packet capture showed expected ICMP and DNS exchanges, including DNS over UDP and TCP.

The host firewall was active with a default-deny inbound policy and explicit source-restricted SSH exceptions. Several services were listening, but their exposure differed according to their socket bindings and firewall policy.

No confirmed compromise or exploitable vulnerability was established by these tests.

## 2. Assessment Objectives

- Identify network interfaces and routing decisions.
- Validate local and external connectivity.
- Examine DNS resolution and resolver configuration.
- Capture and interpret basic network protocols.
- Identify listening TCP and UDP services.
- Review firewall policy and service exposure.
- Document security observations and limitations.

## 3. Environment and Tools

The assessment was performed in a controlled Linux virtual-machine lab.

Tools used:
- ip
- ping
- tracepath
- curl
- dig
- nslookup
- resolvectl
- tcpdump
- ss
- systemctl
- UFW

## 4. Key Results

### 4.1 Network configuration and routing
Two network interfaces were operational. The host had multiple routing entries, including default routes with different metrics. Route lookup confirmed that the selected route depended on the destination and routing-table precedence.

### 4.2 Connectivity
The gateway and an external IPv4 destination both responded to four ICMP probes. An HTTPS request returned HTTP 200.

### 4.3 DNS
A and AAAA queries completed successfully. The local resolver used a loopback stub, and packet inspection observed DNS exchanges over UDP and TCP.

### 4.4 Packet analysis
The capture showed expected ICMP requests/replies and DNS query/response exchanges. TCP DNS connection establishment and closure were observed. Checksum warnings were not treated as proof of corruption or attack.

### 4.5 Services and firewall
UFW was active with inbound deny and outbound allow defaults. SSH had explicit source-restricted allow rules and listened on IPv4 and IPv6 wildcard sockets.

Apache listened on wildcard TCP port 80, while no general inbound HTTP allow rule appeared in the displayed firewall configuration. CUPS and the local DNS resolver were bound to loopback. Avahi had wildcard UDP listeners, including mDNS.

## 5. Security Findings and Recommendations

### Observation 1 — SSH is listening on all local IPv4 and IPv6 interfaces
**Assessment:** The firewall contained source-restricted SSH allow rules and a default-deny inbound policy.

**Recommendation:** Maintain source restrictions and periodically validate the approved management sources, including IPv6.

### Observation 2 — Apache is listening on TCP port 80
**Assessment:** The service was listening, but the displayed firewall policy did not contain a general inbound HTTP allow rule. Listening does not establish remote reachability.

**Recommendation:** Confirm whether the web service is required and whether HTTP access is intended. Apply firewall restrictions consistent with the service's purpose.

### Observation 3 — Avahi has wildcard UDP listeners
**Assessment:** Multicast DNS discovery may increase network visibility, but the observation alone does not establish a vulnerability.

**Recommendation:** Confirm operational need and restrict or disable the service if it is unnecessary.

### Observation 4 — DNS configuration uses multiple configured paths
**Assessment:** DNS traffic was observed using more than one resolver path during testing. The exact resolver-selection behavior was not fully established.

**Recommendation:** Review per-interface DNS configuration and resolver policy if predictable DNS routing is a requirement.

## 6. Overall Assessment

The host had working network connectivity and an active inbound firewall policy. The investigation identified services and configuration choices that should be reviewed in context, particularly Apache exposure, Avahi discovery and DNS resolver configuration.

The available evidence did not establish an exploitable vulnerability or compromise. Findings are limited to the configuration and traffic observed during this lab assessment.

## 7. Scope and Limitations

- This was a controlled lab assessment, not a full penetration test.
- Testing focused on network fundamentals and protocol analysis.
- No exhaustive port scan or application vulnerability assessment was performed as part of this project.
- Packet capture was limited and targeted.
- Successful connectivity tests do not prove universal service availability or security.
- Sensitive host, account, network and address details are intentionally excluded from the public report.

## 8. Evidence Index

- `Evidence/01-network-and-connectivity.md`
- `Evidence/02-dns-resolution.md`
- `Evidence/03-packet-capture-analysis.md`
- `Evidence/04-services-and-firewall.md`

## 9. Conclusion

This project established practical familiarity with Linux network inspection, route analysis, DNS investigation, packet capture, socket enumeration and firewall review.

The key lesson is that a listening service is not automatically an exposed vulnerability. Sound assessment requires correlating the service, socket binding, firewall policy, network path and demonstrated impact.
