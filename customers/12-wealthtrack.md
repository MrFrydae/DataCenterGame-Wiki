# 12 · Wealth Track

[<img src="../images/logos/12-wealthtrack.webp" alt="Wealth Track" width="170">](../images/logos/12-wealthtrack.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md) · [Maximum-density SAN rack](../Storage.md#maximum-density-256-tb-san-rack)

**480,000 IOPS across four apps** · Required reputation: **165**.

Three service cards were open at capture: App 0 needs TCP 443 Internet access and 256 TB storage; App 1 needs 400 TB storage. Together the unfinished requests reduce customer income by 75%; each offers a 10,000 reward.

## Compute plan

Use the player's seven-position rack pattern: position 1 (top) is a 3U 5,000 IOPS server; positions 2–7 are 7U 12,000 IOPS servers. “Next rack” is the next rack of the corresponding server family, not a physical rack ID.

| App | Required IOPS | Starting position | Allocation (top-down) | 3U | 7U | Servers | Planned IOPS | Next free |
| --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 0 · SystemX | 100,000 | 1 | Current 1–7; next 1–3 | 2 | 8 | 10 | 106,000 | 4 |
| 1 · RISC | 200,000 | 3 | Current 3–7; next 1–7; next 1–6 | 2 | 16 | 18 | 202,000 | 7 |
| 2 · Mainframe | 80,000 | 4 | Current 4–7; next 1–4 | 1 | 7 | 8 | 89,000 | 5 |
| 3 · GPU | 100,000 | 1 | Current 1–7; next 1–3 | 2 | 8 | 10 | 106,000 | 4 |
| **Total** | **480,000** | | | **7** | **39** | **46** | **503,000** | |

These were the suggested allocations from the supplied starting positions, not an inventory of what was actually installed. The player's later stated starting positions for Customer 13 supersede the planned next-free slots. Reduce standalone compute allocations only after measuring actual IOPS contributed by SAN servers.

## Suggested routes

| App | Source VLAN | Source subnet | Source gateway | Target VLAN | Wall subnet | Wall gateway | Route type |
| --- | ---: | --- | --- | ---: | --- | --- | --- |
| 0 · SystemX | 1120 | `10.12.10.0/24` | `10.12.10.1` | 628 | `10.25.14.0/27` | `10.25.14.1` | Firewall IP |
| 1 · RISC | 1121 | `10.12.20.0/24` | `10.12.20.1` | 541 | `69.4.8.0/26` | `69.4.8.1` | App route |
| 2 · Mainframe | 1122 | `10.12.30.0/24` | `10.12.30.1` | 688 | `48.13.12.0/27` | `48.13.12.1` | App route |
| 3 · GPU | 1123 | `10.12.40.0/24` | `10.12.40.1` | 804 | `172.30.12.0/27` | `172.30.12.1` | App route |
| 0 · SAN Ethernet | 1124 | `10.12.11.0/24` | `10.12.11.1` | 628 | `10.25.14.0/27` | `10.25.14.1` | App route; verify Internet path |
| 1 · SAN Ethernet | 1125 | `10.12.21.0/24` | `10.12.21.1` | 541 | `69.4.8.0/26` | `69.4.8.1` | App route |

Server mask: **255.255.255.0**. Start hosts at .11. Wall masks are /27 = 255.255.255.224 and /26 = 255.255.255.192. The source networks are proposals; check for overlaps and test one server from each extra source before moving the remaining pool. SAN VLANs are for Ethernet, not HBA fibers. If the game does not credit two sources for one app, use the existing compute subnet instead.

### App 0 Internet request

1. Create the new subnet and route to target VLAN **628**, with the target IP pointing to the reachable firewall, not the wall gateway.
2. Place the firewall in the path and connect its output to the Internet device.
3. Allow outbound TCP destination port **443**. Verify route, allowed port and Internet reachability.
4. If SAN servers also need this Internet path, verify the corresponding App 0 source and firewall rule separately.

The captured request showed Internet reachability already OK but the route and port rule incomplete. No actual firewall address was supplied. See [Internet access](../Requests.md#internet-access).

## Storage requests

| Application | Target | Maximum-density racks | Full single-path bandwidth design |
| --- | ---: | ---: | ---: |
| SystemX | 256 TB | 1 rack, 8 servers at 32 TB | 2 racks, 16 servers at 16 TB |
| RISC | 400 TB | 2 racks, 13 assigned servers | 4 racks, 25 assigned servers at 16 TB |
| **Total** | **656 TB** | **3 racks, 21 assigned servers** | **6 racks, 41 assigned servers** |

### Maximum-density allocation

The [256 TB rack wiring and capacity guide](../Storage.md#maximum-density-256-tb-san-rack) uses both HBA paths. Populate each of the two shelves with 16 × 3.84 TB disks for 134.4 TB effective per shelf (N+2, 2.5× reduction). Assign 16 TB per shelf per fully loaded server.

| Rack | App | Upper shelf assignment | Lower shelf assignment | Assigned |
| --- | --- | --- | --- | ---: |
| 1 | SystemX | 8 × 16 TB | 8 × 16 TB | 256 TB |
| 2 | RISC | 8 × 16 TB | 8 × 16 TB | 256 TB |
| 3 | RISC | 4 × 16 TB + 1 × 8 TB | 4 × 16 TB + 1 × 8 TB | 144 TB |
| **Total** | | **328 TB** | **328 TB** | **656 TB** |

Rack 3 has 112 TB of unassigned full-performance capacity, including three unused servers (96 TB) and 16 TB of remaining bandwidth on the partially allocated server. Assign storage to a different customer only after checking that server's app and Ethernet assignment; one server cannot be assumed to serve two apps simultaneously. The 112 TB is bandwidth headroom, not a guarantee of cross-customer assignment.

For 3 complete racks: 24 server positions, 6 SAN switches, 6 shelves, 96 × 3.84 TB disks, 96 fiber runs with all positions wired. Capacity is 806.4 TB effective (768 TB aggregate full-performance design ceiling). The 656 TB target does not require filling all positions; both paths must remain up for 32 TB/server. Confirm the actual full-performance counters.

## Cable colors

The customer logo uses yellow. Keep yellow dominant and use accent hues for workload identification (suggested, not an observed installed cable palette).

| SystemX | RISC | Mainframe | GPU | SAN Ethernet |
| --- | --- | --- | --- | --- |
| `#FFD200` | `#C9B34A` yellow-blue/olive | `#D3A14D` yellow-purple/gold | `#C5D83E` yellow-green | `#4A3D11` dark yellow |

SAN fiber colors are independent of customer Ethernet colors; use distinct fabrics A and B.
