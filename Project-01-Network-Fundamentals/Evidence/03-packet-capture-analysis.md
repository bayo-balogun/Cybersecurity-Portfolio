# Packet Capture and Protocol Analysis

## Objective
Observe network traffic and distinguish expected protocol exchanges.

## Tool
tcpdump

## Commands
| Command | Purpose |
|---|---|
| `sudo tcpdump -i any -nn -c 30 'icmp or udp port 53 or tcp port 53'` | Captures a limited sample of ICMP and DNS traffic across interfaces. |
| `sudo tcpdump -i <interface> -nn -vvv 'host <DNS-server> and port 53'` | Captures detailed DNS traffic to or from a specified resolver. |

## Observations
- ICMP echo requests and replies were observed during connectivity tests.
- DNS requests and responses were observed.
- UDP DNS traffic was observed.
- A TCP DNS session was observed, including connection establishment, data exchange and connection closure.
- The tested DNS queries completed successfully.
- The capture reported zero packets dropped by the kernel during the recorded test.

## Interpretation
The capture showed expected ICMP and DNS exchanges. It also demonstrated that DNS can operate over both UDP and TCP.

Some outgoing packet checksum warnings appeared in the capture. These can occur when checksum offloading is handled by the network interface or virtual network adapter. The warnings alone do not establish packet corruption or malicious activity.

## Limitations
- This was a short, targeted capture, not continuous network monitoring.
- The absence of suspicious traffic in this sample does not prove the network is free of malicious activity.
- No conclusion about DNS integrity should be drawn from successful resolution alone.
- Raw packet captures are intentionally excluded from the public repository.
