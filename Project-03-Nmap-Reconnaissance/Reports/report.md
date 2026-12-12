# Project 03 — Nmap Reconnaissance and Apache Security Assessment

## 1. Executive Summary

This project involved an authorised security assessment of a personally controlled Ubuntu Linux virtual machine. Nmap was used to discover the target, identify exposed services, enumerate SSH characteristics, and assess network reachability.

The investigation also examined the target's firewall configuration and Apache HTTP service. A configuration weakness was identified: three commonly used HTTP security headers were not present in the tested responses.

Apache's `mod_headers` module was enabled, and three security headers were configured. Subsequent testing confirmed that all three headers appeared on both successful and HTTP 404 responses.

No exploitation was performed. The assessment focused on reconnaissance, service enumeration, configuration review, evidence collection, and controlled security hardening.

## 2. Scope and Authorisation

- **Assessment type:** Internal network reconnaissance and web-server configuration assessment.
- **Target:** `TARGET_IP` — authorised Ubuntu virtual machine.
- **Scanner:** `SCANNER_IP` — Kali Linux virtual machine.
- **Tools:** Nmap 7.95, curl, Apache utilities, Linux networking tools, UFW and systemd.
- **Authorisation:** Testing was restricted to the personally controlled target.
- **Testing boundary:** No subnet-wide scanning, external scanning, exploitation, or denial-of-service testing.

## 3. Host Discovery and Network Reconnaissance

### 3.1 Connectivity validation

The scanner's route to the target was checked, and ICMP connectivity was verified.

Four ping packets were transmitted and received, with no packet loss.

### 3.2 Nmap host discovery

Command:

```bash
sudo nmap -sn -n TARGET_IP
```

Result: The target was identified as online.

### 3.3 TCP SYN scan

Command:

```bash
sudo nmap -sS -n TARGET_IP
```

Key observation:

- TCP 22: Open.
- The remaining 999 default top TCP ports: Filtered.

**Interpretation:** The target accepted connections on SSH, while the other tested ports generally did not respond because of filtering or other network controls.

## 4. SSH Service Enumeration

### 4.1 Service and version detection

Command:

```bash
sudo nmap -sV -p 22 -n TARGET_IP
```

Identified service:

- OpenSSH 9.6p1.
- Ubuntu package release information was returned.
- SSH protocol version 2.0.

Software version identification does not independently establish that a vulnerability exists.

### 4.2 SSH algorithm enumeration

Command:

```bash
sudo nmap -p 22 -sV --script ssh2-enum-algos -n TARGET_IP
```

The service advertised modern key-exchange and encryption algorithms, alongside some algorithms requiring review, including HMAC-SHA1-based MAC options.

The presence of HMAC-SHA1 does not by itself establish an exploitable weakness. Algorithm suitability must be evaluated in context.

### 4.3 SSH host-key enumeration

Command:

```bash
sudo nmap -p 22 --script ssh-hostkey -n TARGET_IP
```

The SSH host-key fingerprints observed remotely were compared with the corresponding public host-key fingerprints on the Ubuntu machine. They matched.

No private keys were collected or exposed.

## 5. Operating-System Detection

Command:

```bash
sudo nmap -O -n TARGET_IP
```

Nmap returned an unreliable OS identification because it could not obtain the required combination of open and closed port responses.

The highest fingerprint match was a Linux kernel range, but it did not accurately identify the installed kernel.

**Assessment:** OS fingerprinting was inconclusive. The firewall was not weakened simply to improve fingerprint accuracy.

## 6. Firewall and Listening-Service Investigation

The target's listening sockets were reviewed using:

```bash
sudo ss -lntup
```

Key observations:

- SSH listened on wildcard IPv4 and IPv6 addresses.
- Apache listened on TCP port 80.
- CUPS listened on loopback addresses.
- DNS resolver sockets were bound to loopback.
- Avahi was listening on UDP sockets.

A listening socket does not automatically mean that a service is remotely reachable.

### 6.1 UFW configuration

The firewall was active with:

- Default incoming policy: deny.
- Default outgoing policy: allow.
- SSH access explicitly permitted from authorised sources.

### 6.2 Remote service validation

Command:

```bash
sudo nmap -sS -sV -p 22,80,631 -n TARGET_IP
```

| Port | Service | Result |
|---|---|---|
| 22 | SSH | Open |
| 80 | HTTP | Filtered |
| 631 | IPP/CUPS | Filtered |

### 6.3 Firewall log correlation

The target's kernel firewall logs were examined for blocked TCP port 80 traffic.

The logs contained UFW BLOCK records showing SYN packets from the authorised scanner to the target's TCP port 80.

This correlated with Nmap's filtered result.

Local testing separately confirmed that Apache was operating successfully.

**Conclusion:** The firewall prevented the tested scanner from reaching Apache over TCP port 80, even though Apache was listening and serving requests locally.

This conclusion applies to the tested source and network path, not every possible network path.

## 7. Apache HTTP Service Assessment

### 7.1 Local service validation

Command:

```bash
curl -sI http://127.0.0.1/
```

Result:

- HTTP 200 OK.
- Apache identified itself in the Server response header.
- The default Apache Ubuntu page was served.

The HTTPS listener was not observed during the assessment.

### 7.2 Apache configuration review

The following commands were used:

```bash
sudo apache2ctl -S
sudo apache2ctl -M
sudo ss -lntp
```

The default virtual host used `/var/www/html` as its document root.

The document root contained the default index page.

### 7.3 HTTP methods

The server's advertised methods were inspected with:

```bash
curl -i -X OPTIONS http://127.0.0.1/
```

Advertised methods:

- GET
- POST
- OPTIONS
- HEAD

Individual method tests returned:

| Method | Result |
|---|---|
| GET | 200 |
| HEAD | 200 |
| POST | 200 |
| OPTIONS | 200 |
| PUT | 405 |
| DELETE | 405 |
| TRACE | 405 |

The POST request used an empty body against the static default page. Its HTTP 200 response does not demonstrate that application data was processed or modified.

The 405 responses establish that the tested resource did not allow those methods. They do not independently prove that the methods are disabled at every URL.

### 7.4 Apache security configuration

The existing configuration showed:

- `ServerTokens OS`
- `ServerSignature On`
- `TraceEnable Off`

The server version disclosure was identified as an information-exposure hardening opportunity.

TRACE was explicitly disabled.

## 8. HTTP Security Header Assessment

### 8.1 Initial finding

The initial HTTP response did not contain the following tested headers:

- X-Content-Type-Options
- X-Frame-Options
- Content-Security-Policy
- Strict-Transport-Security

Apache's `mod_headers` module was not loaded.

The existing security configuration contained commented-out examples for X-Content-Type-Options and Content-Security-Policy.

The finding was classified as a security-hardening opportunity, not a confirmed exploitable vulnerability.

### 8.2 Remediation

The Apache headers module was enabled:

```bash
sudo a2enmod headers
```

A separate configuration file was created:

`/etc/apache2/conf-available/security-headers.conf`

Configuration:

```apache
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

The configuration was enabled:

```bash
sudo a2enconf security-headers
```

Apache configuration syntax was validated:

```bash
sudo apache2ctl -t
```

Result:

```text
Syntax OK
```

Apache was gracefully reloaded:

```bash
sudo systemctl reload apache2
```

### 8.3 Post-remediation verification

The HTTP response was checked again using curl.

All three configured headers appeared:

```text
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Referrer-Policy: strict-origin-when-cross-origin
```

A second test requested a nonexistent page.

Results:

| Test | HTTP status | Headers present |
|---|---|---|
| Homepage | 200 OK | All three |
| Nonexistent page | 404 Not Found | All three |

**Remediation result:** Successful. The configured headers were verified on both tested response types.

## 9. Key Findings and Recommendations

| Finding | Assessment | Recommendation |
|---|---|---|
| SSH reachable | Expected, controlled access | Maintain source-restricted firewall rules. |
| HTTP filtered remotely | Firewall control observed | Retain restrictive inbound policy. |
| CUPS loopback binding | Not remotely exposed through the observed binding | Continue monitoring service bindings. |
| SSH algorithm offerings | Some options merit review | Review algorithm policy and compatibility. |
| Apache version disclosure | Information exposure | Consider reducing version detail. |
| Missing response headers | Hardening opportunity | Implement and maintain appropriate headers. |
| HTTPS listener not observed | HTTPS availability not established | Evaluate TLS requirements if remote web access is intended. |
| OS detection inconclusive | Insufficient fingerprint evidence | Record the limitation rather than weakening controls. |

## 10. Limitations

- The assessment covered one authorised virtual machine.
- Network filtering restricted remote service enumeration.
- OS fingerprinting was inconclusive.
- The HTTP assessment was performed locally because remote HTTP traffic was blocked.
- No comprehensive vulnerability scanner or authenticated vulnerability assessment was performed.
- No exploitation or penetration beyond the defined reconnaissance and configuration assessment was attempted.
- HTTPS configuration and TLS security were not assessed.
- The assessment does not establish the security posture of any production environment.

## 11. Lessons Learned

1. An open listening socket does not necessarily mean a service is remotely accessible.
2. Nmap's filtered result should be correlated with firewall logs.
3. Service version detection is not proof of vulnerability.
4. SSH algorithm enumeration helps identify configuration options that deserve review.
5. HTTP status codes and advertised methods must be interpreted in context.
6. Configuration files alone do not prove that security controls are active.
7. Actual HTTP responses provide evidence of effective header configuration.
8. Security hardening should be followed by independent validation.
9. Findings should distinguish confirmed observations from assumptions and recommendations.

## 12. Conclusion

The assessment successfully demonstrated practical network reconnaissance, service enumeration, firewall analysis, Apache configuration review, and HTTP security-header hardening.

The most significant practical outcome was identifying missing response security headers, implementing three appropriate controls, and validating their presence on both successful and error responses.

The project demonstrates an evidence-driven workflow: discover, enumerate, investigate, assess, remediate, and verify.

---

**Project:** 03 — Nmap Reconnaissance and Apache Security Assessment
**Environment:** Isolated, personally controlled virtual-machine lab
**Status:** Reconnaissance and selected hardening exercise completed
