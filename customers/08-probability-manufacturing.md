# 08 · Probability Manufacturing

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**240,000 IOPS across 3 apps** · SFP+ customer connection

![Probability Manufacturing — App 0 requires 100,000 IOPS, App 1 requires 70,000 IOPS, App 2 requires 70,000 IOPS](../images/profiles/08.png)

*In-game artwork. Network values are examples. Check the subnet, gateway and VLAN on your own customer wall.*

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| 0 · Yellow | Multicolor check | 100,000 | 20 | 9 |
| 1 · Blue | Window | 70,000 | 14 | 6 |
| 2 · Magenta | Stacked disks | 70,000 | 14 | 6 |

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
