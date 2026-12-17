# 05 · FakeNews Daily

[<img src="../images/logos/05-fakenews-daily.webp" alt="FakeNews Daily" width="170">](../images/logos/05-fakenews-daily.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**150,000 IOPS across 2 apps** · SFP+ customer connection

[View profile card](../images/profiles/05.png) · [Logo and icon index](../Artwork.md)

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| [<img src="../images/app-types/yellow-hexagon.png" alt="yellow hexagon" width="25">](../images/app-types/yellow-hexagon.png) 0 · Yellow | [<img src="../images/workloads/app02.png" alt="Multicolor check" width="38">](../images/workloads/app02.png) Multicolor check | 100,000 | 20 | 9 |
| [<img src="../images/app-types/blue-circle.png" alt="blue circle" width="25">](../images/app-types/blue-circle.png) 1 · Blue | [<img src="../images/workloads/app09.png" alt="Two overlapping petals" width="38">](../images/workloads/app09.png) Two overlapping petals | 50,000 | 10 | 5 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 15 servers producing 159,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1050 | `10.5.10.0/24` | `10.5.10.1` | 487 | `25.5.14.0/27` | Firewall IP |
| 1 | 1051 | `10.5.20.0/24` | `10.5.20.1` | 625 | `10.2.18.0/28` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. For a firewall route, enter the firewall IP in the route’s target IP field. [Check the field mapping](../Routing.md) before moving servers.

## App 0 · TCP 443

Build the Internet path for App 0 first. Use source 10.5.10.0/24, keep the App 0 wall VLAN as the route target, and enter the firewall address as the target IP. Allow TCP destination port 443 from this source. Connect the firewall output to the Internet device.

Keep App 1 on its own route. The recorded request passed the route, firewall rule and reachability checks. If only reachability is red, trace the firewall output and the Internet device before changing the rule.

![FakeNews Daily completed App 0 Internet access request showing route, TCP 443 and Internet reachability all passed](../images/requests/05-internet.webp)
