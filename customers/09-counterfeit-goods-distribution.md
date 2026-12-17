# 09 · Counterfeit Goods Distribution

[<img src="../images/logos/09-counterfeit-goods-distribution.webp" alt="Counterfeit Goods Distribution" width="170">](../images/logos/09-counterfeit-goods-distribution.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**290,000 IOPS across 3 apps** · SFP+ customer connection

[View profile card](../images/profiles/09.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app04.png" alt="Blue cylinder with top cap" width="38">](../images/workloads/app04.png) Blue cylinder with top cap | 120,000 | 24 | 10 |
| [<img src="../images/app-types/blue-circle.png" alt="blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app03.png" alt="Connected dots" width="38">](../images/workloads/app03.png) Connected dots | 80,000 | 16 | 7 |
| [<img src="../images/app-types/magenta-triangle.png" alt="magenta triangle" width="25">](../images/app-types/magenta-triangle.png) 2 · Magenta | [<img src="../images/workloads/app10.png" alt="Window" width="38">](../images/workloads/app10.png) Window | 90,000 | 18 | 8 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 28 servers producing 308,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1090 | `10.9.10.0/24` | `10.9.10.1` | 995 | `48.13.15.0/27` | App route |
| 1 | 1091 | `10.9.20.0/24` | `10.9.20.1` | 582 | `69.2.15.0/27` | App route |
| 2 | 1092 | `10.9.30.0/24` | `10.9.30.1` | 683 | `59.107.13.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## App 1 · dedicated 40,000 IOPS

Assign App 1 at least 40,000 IOPS inside its dedicated subnet. Eight 5,000 IOPS servers or four 12,000 IOPS servers are enough for that check. Keep 80,000 total on App 1, alongside the separate App 0 and App 2 requirements.

The completed card showed 89,000 / 40,000 IOPS. Before signing Madeep, reserve space for 16 HBA-equipped App 1 servers, two independent SAN paths and an App 2 firewall route.

![Counterfeit Goods Distribution completed App 1 dedicated subnet request showing 89,000 of 40,000 IOPS in the dedicated subnet](../images/requests/09-subnet.webp)
