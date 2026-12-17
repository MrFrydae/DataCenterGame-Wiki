# 02 · Dad Joke Database

[<img src="../images/logos/02-dad-joke-database.webp" alt="Dad Joke Database" width="170">](../images/logos/02-dad-joke-database.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**80,000 IOPS across 1 app** · SFP+ customer connection

[View profile card](../images/profiles/02.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app03.png" alt="Connected dots" width="38">](../images/workloads/app03.png) Connected dots | 80,000 | 16 | 7 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 9 servers producing 101,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1020 | `10.2.10.0/24` | `10.2.10.1` | 861 | `172.30.15.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## Preparation and checks

Sixteen 5,000 IOPS servers exceed the 15-server limit of a 47U rack with two 1U switches. Split the group across two racks or use higher-output compatible servers. Seven 12,000 IOPS servers supply 84,000 IOPS.

Reserve a router interface and a fresh VLAN for the next customer. UFO Download Station introduces a documented dedicated-subnet request.

No separate service request was documented for this customer in this run. Check the service list after signing.
