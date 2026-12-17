# 08 · Probability Manufacturing

[<img src="../images/logos/08-probability-manufacturing.webp" alt="Probability Manufacturing" width="170">](../images/logos/08-probability-manufacturing.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**240,000 IOPS across 3 apps** · SFP+ customer connection

[View profile card](../images/profiles/08.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app02.png" alt="Multicolor check" width="38">](../images/workloads/app02.png) Multicolor check | 100,000 | 20 | 9 |
| [<img src="../images/app-types/blue-circle.png" alt="blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app10.png" alt="Window" width="38">](../images/workloads/app10.png) Window | 70,000 | 14 | 6 |
| [<img src="../images/app-types/magenta-triangle.png" alt="magenta triangle" width="25">](../images/app-types/magenta-triangle.png) 2 · Magenta | [<img src="../images/workloads/app07.png" alt="Disks with orbiting rings" width="38">](../images/workloads/app07.png) Disks with orbiting rings | 70,000 | 14 | 6 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 24 servers producing 260,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1080 | `10.8.10.0/24` | `10.8.10.1` | 222 | `10.25.12.0/27` | App route |
| 1 | 1081 | `10.8.20.0/24` | `10.8.20.1` | 830 | `69.4.15.0/27` | App route |
| 2 | 1082 | `10.8.30.0/24` | `10.8.30.1` | 676 | `10.25.13.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## Preparation and checks

This is the first three-app wall in the recorded sequence. Stage one 100,000 IOPS pool and two 70,000 pools. The two equally sized pools still need different customer targets. Check their blue and magenta markers separately.

Three racks of 15 smaller servers provide only 225,000 IOPS. Reserve a fourth rack or use a higher-output mix. Keep a new App 1 subnet available for Counterfeit Goods Distribution.

No separate service request was documented for this customer in this run. Check the service list after signing.
