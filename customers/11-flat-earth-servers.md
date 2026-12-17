# 11 · Flat Earth Servers

[<img src="../images/logos/11-flat-earth-servers.webp" alt="Flat Earth Servers" width="170">](../images/logos/11-flat-earth-servers.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**410,000 IOPS across 3 apps** · 16 × SFP+ and 4 × QSFP

[View profile card](../images/profiles/11.png) · [Original customer wall](../images/customers/11.webp) · [Logo and icon index](../Artwork.md)

**Start with blue App 1.** Both open requests use that app. Put its entire 120,000 IOPS pool on one new subnet, then assign storage to the HBA-equipped servers in that pool.

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="Yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app04.png" alt="Blue cylinder with top cap" width="38">](../images/workloads/app04.png) Blue cylinder with top cap | 160,000 | 32 | 14 |
| [<img src="../images/app-types/blue-circle.png" alt="Blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app09.png" alt="Two overlapping petals" width="38">](../images/workloads/app09.png) Two overlapping petals | 120,000 | 24 | 10 |
| [<img src="../images/app-types/magenta-triangle.png" alt="Magenta triangle" width="25">](../images/app-types/magenta-triangle.png) 2 · Magenta | [<img src="../images/workloads/app10.png" alt="Window" width="38">](../images/workloads/app10.png) Window | 130,000 | 26 | 11 |

These are alternative sizing examples. Match the workload icon and check actual output. For the 16-server storage plan, App 1 needs an average of **7,500 IOPS per server**. At 5,000 each, use 16 storage-connected servers plus eight more compatible servers for compute.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1110 | `10.11.10.0/24` | `10.11.10.1` | 780 | `69.69.11.0/26` | `69.69.11.1` |
| 1 | 1111 | `10.11.20.0/24` | `10.11.20.1` | 677 | `69.2.12.0/27` | `69.2.12.1` |
| 2 | 1112 | `10.11.30.0/24` | `10.11.30.1` | 720 | `69.2.13.0/27` | `69.2.13.1` |

Use **255.255.255.0** on the server side and start at `.11` in each subnet. Create ordinary app routes. If the router asks for the customer gateway, use the last column. The wall mask is **255.255.255.192** for App 0 and **255.255.255.224** for Apps 1 and 2. Check the destination values against your save.

## App 1 requests

Both cards were open at capture. Each offers **10,000** and reduces customer income by **25%** while open. The two together show a **50%** penalty.

### Dedicated subnet

1. Create `10.11.20.0/24` on VLAN **1111** while the request is active. Route it to App 1 on VLAN **677**.
2. Configure one compatible server at `10.11.20.11` with gateway `10.11.20.1`. Check the route box and confirm the blue app’s IOPS rise.
3. Reach **60,000 IOPS** inside this subnet for the request. Continue to **120,000 IOPS** for the wall. The first 60,000 count toward both targets.

![Open App 1 dedicated subnet request with route pending and 0 of 60,000 IOPS](../images/requests/11-subnet.webp)

### SAN storage

Use the [Madeep wiring plan](../Storage.md#rack-diagrams) as a template with **Flat Earth Servers** selected on the servers. Use separate capacity so Madeep keeps its allocation. The following is a proposed build for Customer 11.

| Group | App 1 server addresses | Shelf assignments | Group total |
| --- | --- | --- | ---: |
| [1](../images/san/madeep-group-1.webp) | `10.11.20.11–18` | Shelves 01 and 02, 8 TB from each per server | 128 TB |
| [2](../images/san/madeep-group-2.webp) | `10.11.20.21–28` | Shelves 03 and 04, 8 TB from each per server | 128 TB |

- Use one dual-port HBA per compatible System X or RISC server. Connect one port to each SAN switch in its group. Check for two paths.
- Follow the diagrams for cabling. Use the [split allocation](../Storage.md#assign-the-space) for storage. Each shelf supplies 64 TB across eight servers. Ten 3.84 TB drives per shelf provided 76.8 TB effective in the earlier build.
- Check **storage at full performance** after each group. Expect 128 TB, then 256 TB. If the counter falls short, check the customer, App 1 network, power and path load before adding disks.

![Open App 1 storage request with 0 GB of 256 TB at full performance and no assigned servers](../images/requests/11-storage.webp)
