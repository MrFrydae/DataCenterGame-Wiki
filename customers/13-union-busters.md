# 13 · Union Busters

[<img src="../images/logos/13-union-busters.webp" alt="Union Busters" width="170">](../images/logos/13-union-busters.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md) · [Maximum-density SAN rack](../Storage.md#maximum-density-256-tb-san-rack)

**550,000 IOPS across four apps** · Required reputation: **200**.

The two visible service cards are for 256 TB storage each, on App 0 (SystemX) and App 1 (RISC). Both were open at capture, for a combined 50% income penalty. Each offers a 10,000 reward.

## Compute plan

Seven positions per compute rack, top-down: position 1 is 3U/5,000 IOPS; positions 2–7 are 7U/12,000 IOPS.

| App | Required IOPS | Starting position | Allocation (top-down) | 3U | 7U | Servers | Planned IOPS | Next free |
| --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 0 · SystemX | 100,000 | 7 | Current 7; next 1–7; next 1–2 | 2 | 8 | 10 | 106,000 | 3 |
| 1 · RISC | 100,000 | 3 | Current 3–7; next 1–4 | 1 | 8 | 9 | 101,000 | 5 |
| 2 · Mainframe | 250,000 | 5 | Current 5–7; next 1–7; next 1–7; next 1–6 | 3 | 20 | 23 | 255,000 | 7 |
| 3 · GPU | 100,000 | 4 | Current 4–7; next 1–5 | 1 | 8 | 9 | 101,000 | 6 |
| **Total** | **550,000** | | | **7** | **44** | **51** | **563,000** | |

Next planned positions for Customer 14: SystemX **3**, RISC **5**, Mainframe **7**, GPU **6**. These assume the complete standalone compute plan was installed. SAN server IOPS can offset compute demand; measure before committing changes to the rolling positions.

## Suggested routes

| App | Source VLAN | Source subnet | Source gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 · SystemX | 1130 | `10.13.10.0/24` | `10.13.10.1` | 268 | `59.107.12.0/27` | `59.107.12.1` |
| 1 · RISC | 1131 | `10.13.20.0/24` | `10.13.20.1` | 587 | `172.16.13.0/27` | `172.16.13.1` |
| 2 · Mainframe | 1132 | `10.13.30.0/24` | `10.13.30.1` | 179 | `25.5.8.0/26` | `25.5.8.1` |
| 3 · GPU | 1133 | `10.13.40.0/24` | `10.13.40.1` | 166 | `48.13.14.0/27` | `48.13.14.1` |
| 0 · SAN Ethernet | 1134 | `10.13.11.0/24` | `10.13.11.1` | 268 | `59.107.12.0/27` | `59.107.12.1` |
| 1 · SAN Ethernet | 1135 | `10.13.21.0/24` | `10.13.21.1` | 587 | `172.16.13.0/27` | `172.16.13.1` |

Server mask: **255.255.255.0**, first host .11. Compute IP ranges: .11–.20 (SystemX), .11–.19 (RISC), .11–.33 (Mainframe), .11–.19 (GPU). For a single SAN rack, use .11–.18 on its corresponding SAN Ethernet subnet. Check the wall values (the screenshot text is small), avoid overlap, and validate the second source on one server before moving a batch. All observed wall masks are /27 except Mainframe /26.

## App 0 and App 1 storage

- **Maximum density:** two total racks, one for each app. Each has 8 servers with 32 TB assigned via two independent fabrics, 16 TB from each of two shelves. This requires both 16 Gbit/s HBA ports to contribute. Losing a fabric removes the bandwidth needed for full performance.
- **Full single-path bandwidth design:** four total racks, two per app. Each server receives 16 TB split 8 + 8 across its two shelves. This is the conservative bandwidth target, subject to an in-game failover test. N+2 disk parity is not shelf replication.

| Equipment | Maximum density | Single-path bandwidth design |
| --- | ---: | ---: |
| Rack groups | 2 | 4 |
| Servers/HBAs | 16 | 32 |
| SAN switches | 4 | 8 |
| Shelves | 4 | 8 |
| 3.84 TB drives per shelf | 16 | 10 |
| Total drives | 64 | 80 |
| Shelf-to-switch fibers | 32 | 64 |
| Server-to-switch fibers | 32 | 64 |
| Effective capacity | 537.6 TB | 614.4 TB |
| Assigned capacity | 512 TB | 512 TB |

Check each app’s storage target **separately**: 256 TB for SystemX; 256 TB for RISC. Each app should also reach 100,000 IOPS. The capture showed 0 GB for both requests, so completion and failover are not yet verified.

[Full port-by-port diagram](../images/san/max-density/wiring.svg) · [Capacity and allocation diagram](../images/san/max-density/capacity.svg) · [LAN switch/uplink diagram](../images/san/max-density/lan.svg).

![Maximum-density 256 TB SAN rack wiring](../images/san/max-density/wiring.svg)

## Cable colors (suggested)

| SystemX | RISC | Mainframe | GPU | SAN Ethernet |
| --- | --- | --- | --- | --- |
| `#FF4933` | `#A84673` | `#C52C83` | `#AE6938` | `#462024` |

Red is the primary customer hue. Use separate A/B fiber colors and the standard yellow/red LAN uplink convention.
