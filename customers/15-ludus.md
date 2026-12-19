# 15 · Ludus

[<img src="../images/logos/15-ludus.webp" alt="Ludus" width="170">](../images/logos/15-ludus.webp)

[Customer index](../README.md) · [Route planner](../Routing.md) · [Service requests](../Requests.md)

**720,000 IOPS across four apps** · Required reputation: **285**.

## Compute plan

| App | Required IOPS | At 5,000 IOPS each | At 12,000 IOPS each |
| --- | ---: | ---: | ---: |
| 0 · SystemX (yellow) | 300,000 | 60 | 25 |
| 1 · RISC (blue) | 140,000 | 28 | 12 |
| 2 · Mainframe (purple) | 140,000 | 28 | 12 |
| 3 · GPU (green) | 140,000 | 28 | 12 |
| **Total** | **720,000** | **144** | **61** |

These are alternative sizing examples, not a prescribed rack layout. Choose compatible equipment, round up separately for each app, and verify the actual IOPS before counting spare capacity. Allow additional capacity if full performance must be maintained after a server failure.

## Suggested routes

| App | Source VLAN | Source subnet | Source gateway | Target VLAN | Wall subnet | Wall gateway |
| --- | ---: | --- | --- | ---: | --- | --- |
| 0 · SystemX | 1150 | `10.15.10.0/24` | `10.15.10.1` | 698 | `59.107.6.0/25` | `59.107.6.1` |
| 1 · RISC | 1151 | `10.15.20.0/24` | `10.15.20.1` | 159 | `10.2.15.0/27` | `10.2.15.1` |
| 2 · Mainframe | 1152 | `10.15.30.0/24` | `10.15.30.1` | 753 | `25.5.12.0/27` | `25.5.12.1` |
| 3 · GPU | 1153 | `10.15.40.0/24` | `10.15.40.1` | 731 | `192.20.15.0/27` | `192.20.15.1` |

Server mask: **255.255.255.0**. Start host addresses at .11. Wall masks: SystemX /25 (255.255.255.128); other apps /27 (255.255.255.224). Check wall values in your save.

## App 3 dedicated subnet

**Completed in the captured service card:** route OK; 142,000 / 70,000 IOPS credited, 72,000 IOPS above the service target. Reward: 10,000.

The suggested GPU source VLAN 1153, subnet `10.15.40.0/24`, gateway `10.15.40.1`, routes to App 3 target VLAN 731. A separate additional subnet is unnecessary if the existing route and credited IOPS already satisfy both checks. The screenshot confirms completion, not the actual configured source address. Leave the working configuration intact.

No other service request was captured for this customer.
