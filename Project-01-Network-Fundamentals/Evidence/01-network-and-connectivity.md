# Network Interfaces, Routing and Connectivity

## Objective
Inspect network interfaces, routing decisions and basic connectivity.

## Tools
- ip
- ping
- tracepath
- curl

## Commands
| Command | Purpose |
|---|---|
| `ip addr` | Displays network interfaces and assigned addresses. |
| `ip route` | Displays the IPv4 routing table. |
| `ip route get 1.1.1.1` | Shows the route selected for a destination. |
| `ping -c 4 <gateway>` | Tests ICMP connectivity to the gateway. |
| `ping -c 4 1.1.1.1` | Tests external IPv4 connectivity. |
| `curl -I --max-time 10 https://example.com` | Tests HTTPS connectivity and retrieves response headers. |
| `tracepath <destination>` | Examines the network path and path MTU information. |

## Observations
- Two network interfaces were configured and operational.
- The system had two default routes with different metrics.
- The preferred route to an external IPv4 destination used the interface with the lower-metric default route.
- Directly connected network destinations used their respective connected routes.
- Gateway connectivity succeeded: 4/4 replies.
- External IPv4 connectivity succeeded: 4/4 replies.
- HTTPS connectivity succeeded with an HTTP 200 response.

## Interpretation
The host had working local and external network connectivity during testing. Route selection depended on destination and routing-table precedence.

## Limitations
- Successful ICMP tests do not establish that every protocol or service is reachable.
- A successful HTTPS request confirms connectivity at test time, not continuous availability.
- Interface drop counters should be monitored, but counters alone do not establish a fault or malicious activity.
