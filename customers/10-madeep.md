# 10 · Madeep

[<img src="../images/logos/10-madeep.webp" alt="Madeep" width="170">](../images/logos/10-madeep.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**350,000 IOPS across 3 apps** · SFP+ customer connection

[View profile card](../images/profiles/10.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app01.png" alt="Interlocking loops" width="38">](../images/workloads/app01.png) Interlocking loops | 140,000 | 28 | 12 |
| [<img src="../images/app-types/blue-circle.png" alt="blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app09.png" alt="Two overlapping petals" width="38">](../images/workloads/app09.png) Two overlapping petals | 100,000 | 20 | 9 |
| [<img src="../images/app-types/magenta-triangle.png" alt="magenta triangle" width="25">](../images/app-types/magenta-triangle.png) 2 · Magenta | [<img src="../images/workloads/app01.png" alt="Interlocking loops" width="38">](../images/workloads/app01.png) Interlocking loops | 110,000 | 22 | 10 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 41 servers producing 359,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1100 | `10.10.10.0/24` | `10.10.10.1` | 646 | `192.20.12.0/27` | App route |
| 1 | 1101 | `10.10.20.0/24` | `10.10.20.1` | 364 | `69.4.13.0/27` | App route |
| 2 | 1102 | `10.10.30.0/24` | `10.10.30.1` | 891 | `168.10.12.0/27` | Firewall IP |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. For a firewall route, enter the firewall IP in the route’s target IP field. [Check the field mapping](../Routing.md) before moving servers.

## App 1 · 256 TB and App 2 · TCP 443

### App 2 Internet access

For App 2, point the route at the firewall, retain the magenta customer VLAN, allow TCP 443 and connect the firewall output to the Internet device.

![Madeep completed App 2 Internet access request showing route, TCP 443 and Internet reachability all passed](../images/requests/10-internet.webp)

### App 1 storage

For App 1, distribute 256 TB across 16 servers. Both requests were completed.

Use two groups of eight App 1 servers. On each group’s two shelves, assign 8 TB per server per shelf. Each server receives 16 TB and each shelf supplies 64 TB. Verify 128 TB at full performance after the first group and 256 TB after both. Keep App 1 at 100,000 IOPS as well. Sixteen 5,000 IOPS machines supply only 80,000, so add 20,000 or use faster machines.

[Rack diagrams and port IDs](../Storage.md#rack-diagrams) · [Shelf settings](../Storage.md#shelf-settings) · [Allocation screens](../Storage.md#allocation-screens)

| [Group 1 · Servers 01–08](../images/san/madeep-group-1.webp) | [Group 2 · Servers 09–16](../images/san/madeep-group-2.webp) |
| :---: | :---: |
| [![A1 and B1 with shelves 01 and 02](../images/san/madeep-group-1.webp)](../images/san/madeep-group-1.webp) | [![A2 and B2 with shelves 03 and 04](../images/san/madeep-group-2.webp)](../images/san/madeep-group-2.webp) |

Select a rack to enlarge it. The shelf labels show an alternative assignment of 16 TB each to four servers per shelf. To reproduce the completed setup, follow the same cables and [split each server’s 16 TB across both shelves](../Storage.md#assign-the-space).

[View both groups and all 64 fiber runs](../images/san/overview.png)

### Completed storage request

![Madeep completed App 1 storage request showing 256 TB at full performance across 16 servers](../images/requests/10-storage.webp)

## Separate SAN location

If the SAN-backed servers are in a different row, an optional second App 1 source is VLAN **1103**, subnet `10.10.21.0/24`, gateway `10.10.21.1`. Use `.11–.18` for the first eight hosts and `.21–.28` for the second eight. Target the same App 1 wall VLAN as the original route. Test one server first. If both routes cannot coexist, keep the original App 1 source for all of them.

[Open the shelf wiring, drive counts and allocation steps](../Storage.md).
