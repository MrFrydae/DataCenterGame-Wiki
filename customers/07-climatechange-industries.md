# 07 · ClimateChange Industries

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**190,000 IOPS across 2 apps** · SFP+ customer connection

![ClimateChange Industries — App 0 requires 100,000 IOPS, App 1 requires 90,000 IOPS](../images/profiles/07.png)

*In-game artwork. Network values are examples. Check the subnet, gateway and VLAN on your own customer wall.*

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| 0 · Yellow | Window | 100,000 | 20 | 9 |
| 1 · Blue | Window | 90,000 | 18 | 8 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 18 servers producing 195,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1070 | `10.7.10.0/24` | `10.7.10.1` | 594 | `10.25.15.0/27` | App route |
| 1 | 1071 | `10.7.20.0/24` | `10.7.20.1` | 824 | `168.10.14.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## App 1 · dedicated 45,000 IOPS

Reserve the blue App 1 route for the dedicated network. Put nine 5,000 IOPS servers or four 12,000 IOPS servers there to cover the 45,000 threshold. Bring App 1 to 90,000 total and leave App 0 at 100,000 or more.

The request showed 94,000 / 45,000 IOPS with the route accepted. Both app icons can look similar. Use the blue marker and the wall VLAN to verify the right app.

![ClimateChange Industries completed App 1 dedicated subnet request showing 94,000 of 45,000 IOPS in the dedicated subnet](../images/requests/07-subnet.webp)
