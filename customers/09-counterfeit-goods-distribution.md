# 09 · Counterfeit Goods Distribution

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**290,000 IOPS across 3 apps** · SFP+ customer connection

![Counterfeit Goods Distribution — App 0 requires 120,000 IOPS, App 1 requires 80,000 IOPS, App 2 requires 90,000 IOPS](../images/profiles/09.png)

*In-game artwork. Network values are examples. Check the subnet, gateway and VLAN on your own customer wall.*

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| 0 · Yellow | Blue cylinder with top cap | 120,000 | 24 | 10 |
| 1 · Blue | Connected dots | 80,000 | 16 | 7 |
| 2 · Magenta | Window | 90,000 | 18 | 8 |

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
