# 04 · TaxHaven Holdings

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**120,000 IOPS across 1 app** · SFP+ customer connection

![TaxHaven Holdings — App 0 requires 120,000 IOPS](../images/profiles/04.png)

*In-game artwork. Network values are examples. Check the subnet, gateway and VLAN on your own customer wall.*

## Capacity before signing

| App | Workload icon | Required IOPS | At 5,000 each | At 12,000 each |
| --- | --- | ---: | ---: | ---: |
| 0 · Yellow | Stacked disks | 120,000 | 24 | 10 |

The last two columns are alternative sizing examples using compatible servers. Round up per app. One working setup had 11 servers producing 125,000 IOPS across this customer. The minimum machine count depends on the equipment you use.

## Suggested routes

| App | Source VLAN | Server subnet | Server gateway | Example target VLAN | Example wall subnet | Route type |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 | 1040 | `10.4.10.0/24` | `10.4.10.1` | 978 | `10.2.13.0/27` | App route |

Use mask `255.255.255.0` for these server subnets and start hosts at `.11`. Read the target VLAN and subnet from your own wall. [Check the field mapping](../Routing.md) before moving servers.

## Preparation and checks

The customer uses a private target address in this example. Check for overlap with every existing server subnet. A /24 at 10.2.10.0 does not overlap 10.2.13.0/27, but a /16 at 10.2.0.0 would.

Stage two server groups of 60,000 IOPS each. Before signing FakeNews Daily, reserve a firewall path to the Internet device and two separate source networks.

No separate service request was documented for this customer in this run. Check the service list after signing.
