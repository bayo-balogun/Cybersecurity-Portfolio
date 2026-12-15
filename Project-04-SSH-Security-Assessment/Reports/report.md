# Project 04 — SSH Security Assessment

## 1. Executive Summary

This authorised laboratory assessment evaluated network exposure, OpenSSH configuration, cryptographic algorithms, authentication controls, host-key identity, and IPv6 firewall behaviour on an Ubuntu Linux system.

Nmap 7.95 identified SSH on TCP/22 and enumerated its advertised algorithms. The assessment identified SHA-1 MAC availability and password authentication as hardening opportunities. SSH was subsequently configured to remove SHA-1 MACs, disable password authentication, and prohibit direct root login.

Post-hardening tests confirmed successful ED25519 public-key authentication, rejection of password-only authentication, rejection of direct root login, and rejection of a SHA-1-only MAC negotiation. Local and remote ED25519 host-key fingerprints matched.

## 2. Scope and Methodology

- **Scanner:** Kali Linux
- **Target:** Ubuntu Linux 24.04.5 LTS
- **Primary service:** OpenSSH, TCP/22
- **Tools:** Nmap 7.95, OpenSSH client/server utilities, systemctl, UFW
- **Protocols:** IPv4 and IPv6

Testing was restricted to the user's own laboratory systems. No third-party systems were scanned and no exploitation or destructive testing was performed.

## 3. Network Reconnaissance and Enumeration

### 3.1 Baseline Scan

Command:

`sudo nmap -sS -n --reason -oA project04-baseline TARGET_IP`

TCP/22 was open. The other 999 ports in Nmap's default top-1,000 TCP port set were filtered.

Filtered does not mean closed. This was not a full 65,535-port scan.

Evidence: `Evidence/Published/Nmap/baseline-scan.txt`.

### 3.2 SSH Version Detection

Command:

`sudo nmap -sV -p 22 -n --reason -oA project04-ssh-version TARGET_IP`

Observed service: OpenSSH 9.6p1 Ubuntu 3ubuntu13.20.

The banner was consistent with the installed Ubuntu package version. A version banner alone does not establish vulnerability or security.

Evidence: `Evidence/Published/Nmap/ssh-version-detection.txt`.

### 3.3 SSH Algorithm Enumeration

Command:

`sudo nmap -sV -p 22 -n --script ssh2-enum-algos,ssh-hostkey --reason -oA project04-ssh-enumeration TARGET_IP`

The server initially advertised modern algorithms as well as `hmac-sha1` and `hmac-sha1-etm@openssh.com`.

This was treated as a configuration-hardening opportunity, not proof of practical exploitability. Enumeration shows advertised algorithms, not necessarily the algorithm negotiated in a particular session.

Evidence: `Evidence/Published/Nmap/ssh-algorithm-enumeration.txt`.

## 4. Host-Key Validation

The ED25519 fingerprint obtained locally from the Ubuntu console matched the fingerprint calculated from the remotely retrieved public host key.

Fingerprint:

`SHA256:yOVqhVartcbfXK5Fkkv6v+9p/7Vtr1+bDSvaRSVmY+I`

This supports host-key consistency. `ssh-keyscan` alone does not authenticate a server; trust came from comparison with the independently obtained local fingerprint.

Evidence: `Evidence/Published/SSH-Hardening/ssh-host-key-validation.txt`.

## 5. SSH Configuration and Exposure Review

The effective SSH configuration was inspected using `sshd -T`. The assessment also examined SSH socket activation and listening interfaces.

The SSH socket was enabled and active, listening on IPv4 and IPv6 interfaces. The SSH service was active through systemd socket activation.

UFW was configured with default-deny incoming traffic and default-allow outgoing traffic. SSH access was explicitly allowed from the authorised Kali stable IPv4 and IPv6 source addresses.

A listening socket does not, by itself, prove external reachability. Firewall policy and source-address behaviour must also be considered.

## 6. IPv6 Source-Address Investigation

The Kali route lookup selected a temporary IPv6 source address by default.

- Scan using the stable allowlisted source: `22/tcp open`.
- Scan using the automatically selected temporary source: `22/tcp filtered`.

These results are consistent with source-address-specific firewall filtering. The filtered result alone does not identify the exact firewall rule responsible.

The investigation demonstrates why IPv6 privacy addresses and firewall allowlists must be considered together.

Evidence: `Evidence/Published/IPv6/ipv6-source-address-access-control.txt`.

## 7. Security Hardening

The SSH configuration was backed up before modification.

A dedicated SSH configuration drop-in was created to restrict MAC algorithms to UMAC and SHA-2 based options, removing SHA-1 MAC algorithms.

A separate authentication hardening drop-in established:

- `PubkeyAuthentication yes`
- `PasswordAuthentication no`
- `PermitRootLogin no`

Configuration syntax was validated using `sshd -t`, effective settings were checked using `sshd -T`, and the SSH service was reloaded.

The effective authentication policy also showed:

- `KbdInteractiveAuthentication no`
- `MaxAuthTries 6`
- `AuthenticationMethods any`

`AuthenticationMethods any` means any enabled authentication method may be used; it does not enforce multi-factor authentication.

## 8. Post-Hardening Validation

| Test | Result |
|---|---|
| ED25519 client public-key authentication | Successful |
| Password-only authentication | Rejected |
| Direct root SSH login | Rejected |
| SHA-1-only MAC negotiation using AES-CTR | Rejected |
| Local versus remote ED25519 host-key fingerprint | Match |
| SSH configuration syntax validation | Successful |
| SSH socket and service status | Active |

The SHA-1 negative test explicitly used `aes128-ctr`, which requires a separate MAC. This avoided the ambiguity that can arise when testing MAC negotiation with AEAD ciphers such as ChaCha20-Poly1305.

The root login attempt was rejected, and the effective server configuration independently confirmed `PermitRootLogin no`.

Evidence:
- `Evidence/Authentication-Hardening/authentication-validation-summary.txt`
- `Evidence/Authentication-Hardening/project04-final-auth-policy.txt`
- `Evidence/Published/SSH-Hardening/sha1-mac-rejection-test.txt`

## 9. Findings and Recommendations

1. **SSH exposure:** TCP/22 was reachable. Retain source-restricted firewall access and monitor SSH activity.
2. **SHA-1 MAC availability:** SHA-1 MAC options were initially advertised. Their removal reduced unnecessary legacy algorithm exposure.
3. **Password authentication:** Password authentication was initially enabled. Public-key-only authentication was implemented and validated.
4. **Root login:** Direct root SSH login is prohibited by effective configuration.
5. **IPv6 source selection:** Temporary source-address selection affected access through the source-specific firewall policy. Maintain accurate IPv6 allowlists.
6. **Host identity:** The independently compared ED25519 fingerprints matched. Continue verifying host keys through trusted channels.
7. **Additional configuration review:** X11 forwarding and compression should be evaluated against operational requirements; their presence alone does not establish a vulnerability.

## 10. Limitations

- The baseline scan covered Nmap's default top 1,000 TCP ports, not every TCP port.
- Algorithm enumeration reports advertised capabilities, not every negotiated session property.
- A filtered Nmap result does not independently identify the filtering device or rule.
- Findings apply to the tested laboratory host, addresses, configuration, and time of assessment.
- No exploitation or production-environment testing was performed.

## 11. Lessons Learned

- Interpret Nmap port states accurately; filtered is not the same as closed.
- Validate service banners against local package information.
- Distinguish advertised cryptographic algorithms from negotiated algorithms.
- Use effective SSH configuration output rather than relying only on individual configuration-file lines.
- Consider systemd socket activation when investigating service exposure.
- Account for IPv6 temporary addresses when designing source-specific firewall rules.
- Validate security changes with both positive and negative tests.
- Preserve sanitised evidence and avoid publishing raw logs containing unnecessary network identifiers.

## 12. Conclusion

The assessment successfully identified the SSH service, reviewed its cryptographic and authentication configuration, investigated IPv6 access-control behaviour, and implemented targeted hardening.

Independent validation confirmed that the intended authentication and MAC restrictions were effective in the tested environment.

The project demonstrates practical experience with Nmap reconnaissance, OpenSSH security assessment, Linux service and firewall investigation, configuration hardening, and evidence-based validation.
