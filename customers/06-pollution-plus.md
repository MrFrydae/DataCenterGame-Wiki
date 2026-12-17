# 06 · Pollution Plus

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**170,000 IOPS across 2 apps** · SFP+ customer connection

![Pollution Plus — App 0 requires 100,000 IOPS, App 1 requires 70,000 IOPS](../images/profiles/06.png)

*In-game artwork. Network values are examples. Check the subnet, gateway and VLAN on your own customer wall.*

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| 0 · Yellow | Blue cylinder with top cap | 100,000 | 20 | 9 |
| 1 · Blue | Interlocking loops | 70,000 | 14 | 6 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 16 servers producing 178,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1060 | `10.6.10.0/24` | `10.6.10.1` | 732 | `172.16.15.0/27` | App route |
| 1 | 1061 | `10.6.20.0/24` | `10.6.20.1` | 271 | `10.2.14.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## Preparation and checks

Budget each app separately. A measured 100,000 on App 0 and 75,000 on App 1 meets both targets. Moving a 5,000 IOPS machine from App 0 to App 1 would break App 0 even though total output stayed constant.

Keep the two server families labeled by app and reserve another routed subnet for ClimateChange Industries. App 1 on the next customer has a dedicated-subnet requirement.

No separate service request was documented for this customer in this run. Check the service list after signing.
