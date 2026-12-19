# 14 · Existential Crisis Cloud

[<img src="../images/logos/14-existential-crisis-cloud.webp" alt="Existential Crisis Cloud" width="170">](../images/logos/14-existential-crisis-cloud.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md) · [Maximum-density SAN rack](../Storage.md#maximum-density-256-tb-san-rack)

**630,000 IOPS across four apps** · Required reputation: **240**.

Two storage requests: 256 TB for App 0 (SystemX) and 256 TB for App 1 (RISC). Both open at capture (0 GB, zero assigned servers); 10,000 reward each, combined 50% income penalty while open.

## Compute plan

Seven positions per rack, top-down: slot 1 is 3U/5,000 IOPS; slots 2–7 are 7U/12,000 IOPS. Start positions are the player's actual reported cursors, overriding the earlier Customer 13 projected cursors.

| App | Required IOPS | Start | Allocation (top-down, successive racks separated by /) | 3U | 7U | Servers | Planned IOPS | Next free |
| --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 0 · SystemX (yellow) | 120,000 | 6 | 6–7 / 1–7 / 1–3 | 2 | 10 | 12 | 130,000 | 4 |
| 1 · RISC (blue) | 120,000 | 3 | 3–7 / 1–6 | 1 | 10 | 11 | 125,000 | 7 |
| 2 · Mainframe (purple) | 120,000 | 7 | 7 / 1–7 / 1–4 | 2 | 10 | 12 | 130,000 | 5 |
| 3 · GPU (green) | 270,000 | 6 | 6–7 / 1–7 / 1–7 / 1–7 / 1–2 | 4 | 21 | 25 | 272,000 | 3 |
| **Total** | **630,000** | | | **9** | **51** | **60** | **657,000** | |

**Next planned positions for Customer 15:** SystemX **4**, RISC **7**, Mainframe **5**, GPU **3**. The player subsequently reported actual Customer 15 starting positions of **7 / 4 / 5 / 3**; use those in the [Ludus plan](15-ludus.md). This is a standalone compute plan with 27,000 IOPS surplus, not a compute failover guarantee. If the SAN servers contribute to the app's IOPS, measure their contribution before reducing compute allocations or changing rolling positions.

## Suggested routes

| App | Source VLAN | Source subnet | Source gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 · SystemX | 1140 | `10.14.10.0/24` | `10.14.10.1` | 549 | `192.20.13.0/27` | `192.20.13.1` |
| 1 · RISC | 1141 | `10.14.20.0/24` | `10.14.20.1` | 976 | `48.13.13.0/27` | `48.13.13.1` |
| 2 · Mainframe | 1142 | `10.14.30.0/24` | `10.14.30.1` | 593 | `69.2.14.0/27` | `69.2.14.1` |
| 3 · GPU | 1143 | `10.14.40.0/24` | `10.14.40.1` | 474 | `172.30.8.0/26` | `172.30.8.1` |
| 0 · SAN Ethernet | 1144 | `10.14.11.0/24` | `10.14.11.1` | 549 | `192.20.13.0/27` | `192.20.13.1` |
| 1 · SAN Ethernet | 1145 | `10.14.21.0/24` | `10.14.21.1` | 976 | `48.13.13.0/27` | `48.13.13.1` |

**Server mask:** 255.255.255.0. Compute host octets start at .11: SystemX .11–.22, RISC .11–.21, Mainframe .11–.22, GPU .11–.35. Assign each SAN pool .11–.18 on its own Ethernet subnet. Wall masks: /27 = 255.255.255.224; /26 = 255.255.255.192. Wall values were transcribed from a small screenshot; check before configuring. Target IP, if required for the normal app route, is the wall gateway.

The separate SAN Ethernet routes are optional, but necessary to associate those dedicated source subnets with the intended app. Validate on one server before transferring the entire rack. The storage HBA fibers themselves are independent of Ethernet VLANs.

## App 0 and App 1 storage

Use one [maximum-density rack](../Storage.md#maximum-density-256-tb-san-rack) per app: eight servers, each assigned 16 TB from each of two shelves (32 TB per server), 128 TB assigned per shelf. Two independent SAN fabrics with both 16 Gbit/s HBA ports active.

| Equipment / capacity | Per app | Both apps |
| --- | ---: | ---: |
| Racks | 1 | 2 |
| Servers / dual-port HBAs | 8 | 16 |
| Top-of-rack Ethernet switches | 2 | 4 |
| SAN switches | 2 | 4 |
| 16-bay shelves | 2 | 4 |
| 3.84 TB disks (16 per shelf) | 32 | 64 |
| Raw capacity | 122.88 TB | 245.76 TB |
| Usable after N+2 parity | 107.52 TB | 215.04 TB |
| Effective (2.5× reduction) | 268.8 TB | 537.6 TB |
| Assigned | 256 TB | 512 TB |
| Unassigned effective | 12.8 TB | 25.6 TB |
| SAN fibers | 32 | 64 |

Per shelf: 61.44 TB raw − 7.68 TB parity = 53.76 TB usable × 2.5 = 134.4 TB effective. Assign 128 TB; leave 6.4 TB free. N+2 protects against two disk failures, not losing a shelf. The 32 TB/server maximum-density plan requires both HBA paths; a single surviving 16 Gbit/s path cannot maintain the full-performance target. If full single-path bandwidth is required, use four total racks (two per app), 32 servers, eight shelves with ten 3.84 TB disks each, 8 TB per server per shelf (16 TB per server). That is a calculated target, subject to an in-game failure test.

[Full port-by-port wiring](../images/san/max-density/wiring.svg) · [Capacity and allocation](../images/san/max-density/capacity.svg) · [LAN switches/uplinks](../images/san/max-density/lan.svg).

![Maximum-density 256 TB SAN rack wiring](../images/san/max-density/wiring.svg)

Confirm each app independently reaches 256 TB at full performance and 120,000 IOPS. At capture neither service request had been completed; full-performance and failover remain unverified.
