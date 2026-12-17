# 01 · Bermuda Triangle Backup

[<img src="../images/logos/01-bermuda-triangle-backup.webp" alt="Bermuda Triangle Backup" width="170">](../images/logos/01-bermuda-triangle-backup.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**40,000 IOPS across 1 app** · SFP+ customer connection

[View profile card](../images/profiles/01.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/search-app.png" alt="Gear and magnifying glass" width="38">](../images/workloads/search-app.png) Gear and magnifying glass | 40,000 | 8 | 4 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 5 servers producing 53,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1010 | `10.1.10.0/24` | `10.1.10.1` | 849 | `69.2.19.0/28` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## Preparation and checks

Start with one small server group. Keep the first eight 5,000 IOPS servers together so that an incorrect route is easy to spot. The example wall has a /28, so check the mask before entering its details.

Connect the second wall cable to a different access switch. Verify the app stays green when testing each path separately. Leave sixteen more 5,000 IOPS server positions available for Dad Joke Database.

No separate service request was documented for this customer in this run. Check the service list after signing.
