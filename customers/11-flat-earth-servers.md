# 11 · Flat Earth Servers

[<img src="../images/logos/11-flat-earth-servers.webp" alt="Flat Earth Servers" width="170">](../images/logos/11-flat-earth-servers.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**410,000 IOPS across 3 apps** · 16 × SFP+ and 4 × QSFP

[View profile card](../images/profiles/11.png) · [Original customer wall](../images/customers/11.webp) · [Logo and icon index](../Artwork.md)

**Start with blue App 1.** Both open requests use that app. Keep at least 60,000 IOPS on the subnet recognized by the request. Plan for 120,000 IOPS across App 1 and 256 TB at full performance.

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="Yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app04.png" alt="Blue cylinder with top cap" width="38">](../images/workloads/app04.png) Blue cylinder with top cap | 160,000 | 32 | 14 |
| [<img src="../images/app-types/blue-circle.png" alt="Blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app09.png" alt="Two overlapping petals" width="38">](../images/workloads/app09.png) Two overlapping petals | 120,000 | 24 | 10 |
| [<img src="../images/app-types/magenta-triangle.png" alt="Magenta triangle" width="25">](../images/app-types/magenta-triangle.png) 2 · Magenta | [<img src="../images/workloads/app10.png" alt="Window" width="38">](../images/workloads/app10.png) Window | 130,000 | 26 | 11 |

These are alternative sizing examples. Match the workload icon and check actual output. If the 16 storage servers supply all of App 1’s compute, they need an average of **7,500 IOPS per server**. With separate subnets at 5,000 IOPS each, 12 compute servers on VLAN 1111 meet the dedicated request. Another 16 on VLAN 1113 bring the total to 140,000 IOPS if both routes count.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1110 | `10.11.10.0/24` | `10.11.10.1` | 780 | `69.69.11.0/26` | `69.69.11.1` |
| 1 | 1111 | `10.11.20.0/24` | `10.11.20.1` | 677 | `69.2.12.0/27` | `69.2.12.1` |
| 2 | 1112 | `10.11.30.0/24` | `10.11.30.1` | 720 | `69.2.13.0/27` | `69.2.13.1` |
| 1 · Storage servers | 1113 | `10.11.21.0/24` | `10.11.21.1` | 677 | `69.2.12.0/27` | `69.2.12.1` |

Use **255.255.255.0** on the server side and start at `.11` in each subnet. Create ordinary app routes. If the router asks for the customer gateway, use the last column. The wall mask is **255.255.255.192** for App 0 and **255.255.255.224** for Apps 1 and 2. Check the destination values against your save.

## App 1 requests

Both cards were open at capture. Each offers **10,000** and reduces customer income by **25%** while open. The two together show a **50%** penalty.

### Dedicated subnet

1. Create `10.11.20.0/24` on VLAN **1111** while the request is active. Route it to App 1 on VLAN **677**.
2. Configure one compatible server at `10.11.20.11` with gateway `10.11.20.1`. Check the route box and confirm the blue app’s IOPS rise.
3. Reach **60,000 IOPS** inside this subnet for the request. Check **120,000 IOPS** on the wall separately. Avoid moving servers off VLAN 1111 if that would drop the dedicated counter below 60,000.

![Open App 1 dedicated subnet request with route pending and 0 of 60,000 IOPS](../images/requests/11-subnet.webp)

### SAN storage

The fourth subnet is for the storage servers’ **Ethernet ports**. Use VLAN **1113** with gateway `10.11.21.1` and mask `255.255.255.0`. Add an ordinary route to App 1, target VLAN **677**. The HBA fibers connect directly to SAN switches and need no IP addresses.

**Test the second route first.** Keep VLAN 1111 in place. Configure server 01 as `10.11.21.11` and select Flat Earth Servers. Confirm that App 1 gains IOPS, the dedicated request stays green and the first storage assignment counts at full performance. If the game only accepts one source, keep the working VLAN 1111 route and use the same host numbers on `10.11.20.0/24` with gateway `10.11.20.1`. The fiber layout stays the same.

### Rack diagrams

[Open the overview](../images/san/flat-earth/overview.png) · [Print the overview and both racks](../images/san/flat-earth/wiring.pdf)

![Flat Earth Servers App 1 overview with all 64 fiber runs across two independent 128 TB groups](../images/san/flat-earth/overview.png)

| [Group 1 · Servers 01–08](../images/san/flat-earth/group-1.png) | [Group 2 · Servers 09–16](../images/san/flat-earth/group-2.png) |
| :---: | :---: |
| [![A1 and B1, shelves 01–02 and eight servers](../images/san/flat-earth/group-1.png)](../images/san/flat-earth/group-1.png) | [![A2 and B2, shelves 03–04 and eight servers](../images/san/flat-earth/group-2.png)](../images/san/flat-earth/group-2.png) |
| `10.11.21.11` through `10.11.21.18` | `10.11.21.21` through `10.11.21.28` |

Select a rack to enlarge it. Number the servers from top to bottom. Read **A2 / 09** as switch A2, port 09. Each group uses two 16-port switches, two shelves and eight dual-port HBAs.

| Endpoint | Switch A | Switch B |
| --- | --- | --- |
| Upper shelf | P1–P4 → 01–04 | P5–P8 → 01–04 |
| Lower shelf | P1–P4 → 05–08 | P5–P8 → 05–08 |
| Eight servers in order | Left HBA → 09–16 | Right HBA → 09–16 |

Keep A and B independent with no inter-switch cable. Check both paths per server. On **each shelf**, assign **8 TB to each of the eight servers** in its group. That gives 64 TB per shelf, 16 TB per server and 128 TB per group. Ten 3.84 TB drives per shelf provided [76.8 TB effective](../Storage.md#buy-by-effective-capacity) in the Madeep build.

Check for **128 TB at full performance** after Group 1 and **256 TB** after Group 2. This layout is proposed for Flat Earth Servers. The captured request below shows the starting state.

![Open App 1 storage request with 0 GB of 256 TB at full performance and no assigned servers](../images/requests/11-storage.webp)
