# 16 · Healthcare Denial

[<img src="../images/logos/16-healthcare-denial.webp" alt="Healthcare Denial" width="170">](../images/logos/16-healthcare-denial.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**800,000 IOPS across four apps**. Required reputation was not captured.

## Compute requirements

| App | Required IOPS | At 5,000 IOPS each | At 12,000 IOPS each |
| --- | ---: | ---: | ---: |
| 0 · SystemX (yellow) | 160,000 | 32 | 14 |
| 1 · RISC (blue) | 320,000 | 64 | 27 |
| 2 · Mainframe (purple) | 160,000 | 32 | 14 |
| 3 · GPU (green) | 160,000 | 32 | 14 |
| **Total** | **800,000** | **160** | **69** |

These are alternative sizing examples, not a prescribed rack layout. Choose compatible equipment, round up separately for each app, and verify the actual IOPS before counting spare capacity. Allow additional capacity if full performance must be maintained after a server failure. The initial customer wall showed zero servers and zero current speed.

## Suggested routes

| App | Source VLAN | Source subnet | Source gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 · SystemX | 1160 | `10.16.10.0/24` | `10.16.10.1` | 612 | `172.16.9.0/26` | `172.16.9.1` |
| 1 · RISC | 1161 | `10.16.20.0/24` | `10.16.20.1` | 281 | `168.10.7.0/25` | `168.10.7.1` |
| 2 · Mainframe | 1162 | `10.16.30.0/24` | `10.16.30.1` | 913 | `172.30.11.0/26` | `172.30.11.1` |
| 3 · GPU | 1163 | `10.16.40.0/24` | `10.16.40.1` | 342 | `48.13.11.0/26` | `48.13.11.1` |

Server mask: **255.255.255.0**. Wall masks: RISC /25 (255.255.255.128); other apps /26 (255.255.255.192). VLANs 1164–1169 are reserved for additional sources if needed. Keep App 2 target VLAN 913 but point the route's target IP to the reachable firewall, not the wall gateway, when completing the Internet request.

## App 2 Internet request

Reward: 10,000. The unfinished request showed a 25% income penalty.

| Check | At capture |
| --- | --- |
| Subnet route created | OK |
| Firewall allow rule for TCP 443 | Pending |
| Internet device reachable from customer | OK |

On the existing firewall, add an **Allow TCP destination port 443** rule. If the firewall exposes source restrictions, use the actual Mainframe source network (suggested `10.16.30.0/24` / VLAN 1162). Verify all three checks become green. The actual firewall IP was not captured; retain the existing working route and reachable firewall path. Do not replace either simply to match the suggested addresses.

No other service request was captured. Completion of the firewall rule was not confirmed.
