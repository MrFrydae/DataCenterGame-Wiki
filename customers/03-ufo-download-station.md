# 03 · UFO Download Station

[<img src="../images/logos/03-ufo-download-station.webp" alt="UFO Download Station" width="170">](../images/logos/03-ufo-download-station.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**100,000 IOPS across 1 app** · SFP+ customer connection

[View profile card](../images/profiles/03.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app03.png" alt="Connected dots" width="38">](../images/workloads/app03.png) Connected dots | 100,000 | 20 | 9 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 10 servers producing 106,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1030 | `10.3.10.0/24` | `10.3.10.1` | 506 | `59.107.15.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## App 0 · dedicated 50,000 IOPS

Stage all 100,000 IOPS for App 0. For the dedicated subnet, put at least 50,000 IOPS on the new routed network. Ten 5,000 IOPS servers or five 12,000 IOPS servers clear that threshold. Putting the entire app there simplifies future moves.

The successful request showed 106,000 / 50,000 IOPS and a green route. The wall still needs 100,000. If the request clears while the wall stays red, add capacity to App 0.

![UFO Download Station completed App 0 dedicated subnet request showing 106,000 of 50,000 IOPS in the dedicated subnet](../images/requests/03-subnet.webp)
