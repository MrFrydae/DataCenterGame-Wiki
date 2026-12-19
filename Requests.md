# Service request checklist

[Customer index](README.md) · [Routes](Routing.md) · [Storage](Storage.md)

Each of the seventeen cards below showed a **10,000 reward**. Each unfinished request reduces that customer’s income by **25%**. Madeep showed a 50% penalty while both requests were open. A customer with an otherwise healthy wall can still be losing income.

## Completed examples

| Customer | App | What the card requires | Successful result |
| --- | ---: | --- | --- |
| [UFO Download Station](customers/03-ufo-download-station.md) | 0 | Dedicated subnet, 50,000 IOPS | Route OK, 106,000 / 50,000 |
| [FakeNews Daily](customers/05-fakenews-daily.md) | 0 | Internet access over TCP 443 | Route, rule and reachability OK |
| [ClimateChange Industries](customers/07-climatechange-industries.md) | 1 | Dedicated subnet, 45,000 IOPS | Route OK, 94,000 / 45,000 |
| [Counterfeit Goods Distribution](customers/09-counterfeit-goods-distribution.md) | 1 | Dedicated subnet, 40,000 IOPS | Route OK, 89,000 / 40,000 |
| [Madeep](customers/10-madeep.md) | 2 | Internet access over TCP 443 | Route, rule and reachability OK |
| [Madeep](customers/10-madeep.md) | 1 | 256 TB at full performance | 256 TB / 256 TB, 16 servers |
| [Ludus](customers/15-ludus.md#app-3-dedicated-subnet) | 3 | Dedicated subnet, 70,000 IOPS | Route OK, 142,000 / 70,000 |

## Open requests

The latest captures showed Flat Earth Servers with two open App 1 requests (50% penalty), Wealth Track with three open requests (75%), Union Busters with two storage requests (50%), Existential Crisis Cloud with two storage requests (50%), and Healthcare Denial with one Internet request (25%).

| Customer · request | Goal | At capture |
| --- | --- | --- |
| [11 · Dedicated subnet](customers/11-flat-earth-servers.md#dedicated-subnet) | Route to App 1 and deliver 60,000 IOPS on the new subnet | Route pending, 0 IOPS |
| [11 · SAN storage](customers/11-flat-earth-servers.md#san-storage) | 256 TB at full performance | 0 GB, 0 assigned servers |
| [12 · App 0 Internet](customers/12-wealthtrack.md#app-0-internet-request) | TCP 443 | Reachability OK; route and rule pending |
| [12 · App 0 SAN](customers/12-wealthtrack.md#storage-requests) | 256 TB at full performance | 0 GB |
| [12 · App 1 SAN](customers/12-wealthtrack.md#storage-requests) | 400 TB at full performance | 0 GB |
| [13 · App 0 SAN](customers/13-union-busters.md#app-0-and-app-1-storage) | 256 TB at full performance | 0 GB |
| [13 · App 1 SAN](customers/13-union-busters.md#app-0-and-app-1-storage) | 256 TB at full performance | 0 GB |
| [14 · App 0 SAN](customers/14-existential-crisis-cloud.md#app-0-and-app-1-storage) | 256 TB at full performance | 0 GB, 0 assigned servers |
| [14 · App 1 SAN](customers/14-existential-crisis-cloud.md#app-0-and-app-1-storage) | 256 TB at full performance | 0 GB, 0 assigned servers |
| [16 · App 2 Internet](customers/16-healthcare-denial.md#app-2-internet-request) | TCP 443 | Route and Internet reachability OK; allow rule pending |

## Dedicated subnet

Reserve a free VLAN and enough compatible machines before signing. When the request appears, create a fresh subnet on the router, route it to the named app, then move the required performance into that subnet.

| Customer | App’s full wall target | Minimum inside the new subnet | 5,000 IOPS servers for the request |
| --- | ---: | ---: | ---: |
| UFO Download Station | 100,000 | 50,000 | 10 |
| ClimateChange Industries | 90,000 | 45,000 | 9 |
| Counterfeit Goods Distribution | 80,000 | 40,000 | 8 |
| Flat Earth Servers | 120,000 | 60,000 | 12 |

The request threshold is part of the app’s workload. UFO can run its entire 100,000 on the dedicated subnet. You do not need 150,000. If the route is green but the request counter is low, inspect which servers actually moved and whether they are contributing to the right app.

## Internet access

Prepare a reachable firewall and a working cable to the Internet device. These requests use different apps, so a successful FakeNews rule alone does not establish Madeep connectivity.

| Field | FakeNews Daily | Madeep | Wealth Track |
| --- | --- | --- | --- |
| App | 0 | 2 | 0 |
| Example source | 10.5.10.0/24 | 10.10.30.0/24 | 10.12.10.0/24 |
| Example target VLAN | 487 | 891 | 628 |
| Route target IP | Firewall address | Firewall address | Firewall address |
| Rule destination | Any | Any | Any |
| Protocol and destination port | TCP 443 | TCP 443 | TCP 443 |
| Bi-directional | No | No | No |
| Action | Allow | Allow | Allow |

1. Create the router subnet. Set the target VLAN to the wall app and the target IP toward the firewall.
2. Put the firewall in the traffic path between the new subnet and the customer network. Connect its output to the Internet device.
3. Add the outbound allow rule. Use the actual source subnet you created. Check it on both paths if running redundant firewalls.
4. Read the three checks separately. The progress screen tells you which part needs attention.

| Red check | First thing to inspect |
| --- | --- |
| Subnet route | Source network, app number, target VLAN and firewall IP |
| TCP 443 rule | Rule on the firewall that serves this source, protocol, destination port and Allow action |
| Internet device reachable | Firewall output cable, power, upstream path and Internet endpoint |

FakeNews Daily once had a green route and rule but failed reachability. Madeep had a green route and reachability but lacked the rule. These are independent checks.

## Storage at full performance

Reserve HBA-compatible servers for Madeep App 1. Install the cards, wire the storage switches, populate the shelves and assign capacity from each shelf’s server list. Buying 256 TB alone will not advance the counter.

The completed setup used 16 servers with 16 TB each. Use the [SAN build guide](Storage.md) to stage 128 TB at a time. If assigned space exceeds the full-performance counter, inspect per-server bandwidth, paths and customer assignment before adding drives.

For the newer customers, use the [maximum-density 256 TB rack](Storage.md#maximum-density-256-tb-san-rack) as the unit of expansion. Wealth Track's 400 TB RISC request needs one full 256 TB rack and 144 TB assigned on the second; Union Busters and Existential Crisis Cloud use one 256 TB rack per requested app. These are calculated two-path designs, not validated completion records.
