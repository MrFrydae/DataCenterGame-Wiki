# Subnets and routes

[Customer index](README.md) · [Request checks](Requests.md) · [Network design](Networking.md)

The **source** is the network you create for your servers. The **target VLAN** belongs to the customer app. A route connects the two. Changing the target to match your source can send an entire server pool to the wrong app.

## Before creating a route

- Read the wall for the correct app. Copy its VLAN, network, mask and gateway. The examples below come from one run. They may differ from yours.
- Compare every proposed source with your other networks, including customer subnets. Use an unused VLAN and a non-overlapping range. Two different VLAN numbers alone do not prevent an IP overlap.
- Keep working routes in place if you already have a scheme. The numbers below are a suggested convention. The game does not need these particular source addresses.

## Repeatable numbering

For customer number **C** and zero-based app number **A**, use source VLAN `1000 + 10 × C + A`. Reserve ten IDs per customer. Use `10.C.10.0/24`, `10.C.20.0/24`, `10.C.30.0/24` and `10.C.40.0/24` for Apps 0, 1, 2 and 3. Use the decimal numbers without leading zeros.

| Field | Suggested value | Example for customer 7, App 1 |
| --- | --- | --- |
| Source VLAN | First ID in customer block plus app number | 1071 |
| Source subnet | One /24 for the app | 10.7.20.0/24 |
| Server mask | 255.255.255.0 | 255.255.255.0 |
| Server gateway | First host in the source | 10.7.20.1 |
| Server addresses | Start at .11, assign each once | 10.7.20.11 through 10.7.20.28 for 18 servers |
| Target VLAN | App’s wall VLAN | 824 in this save |
| Customer network | Read from the wall | 168.10.14.0/27 |
| Customer gateway | Gateway on the wall | 168.10.14.1 |

For an ordinary **app route**, select the customer app VLAN. If the form asks for the customer gateway, use the gateway on that app’s wall. For **Firewall IP**, keep the customer VLAN but set the route’s **target IP to the reachable firewall address**. The example wall gateway is listed for identification. It is not the firewall address.

## All 42 primary app routes

Click the customer number to open its build plan. The first three network columns after App describe the proposed source and observed wall VLAN. Check the destination on your own wall.

| Customer | App | Source VLAN | Source network | Wall VLAN | Wall network | Wall gateway | Target |
| --- | ---: | ---: | --- | ---: | --- | --- | --- |
| [01](customers/01-bermuda-triangle-backup.md) | 0 | 1010 | `10.1.10.0/24` | 849 | `69.2.19.0/28` | `69.2.19.1` | App route |
| [02](customers/02-dad-joke-database.md) | 0 | 1020 | `10.2.10.0/24` | 861 | `172.30.15.0/27` | `172.30.15.1` | App route |
| [03](customers/03-ufo-download-station.md) | 0 | 1030 | `10.3.10.0/24` | 506 | `59.107.15.0/27` | `59.107.15.1` | App route |
| [04](customers/04-taxhaven-holdings.md) | 0 | 1040 | `10.4.10.0/24` | 978 | `10.2.13.0/27` | `10.2.13.1` | App route |
| [05](customers/05-fakenews-daily.md) | 0 | 1050 | `10.5.10.0/24` | 487 | `25.5.14.0/27` | `25.5.14.1` | Firewall IP |
| [05](customers/05-fakenews-daily.md) | 1 | 1051 | `10.5.20.0/24` | 625 | `10.2.18.0/28` | `10.2.18.1` | App route |
| [06](customers/06-pollution-plus.md) | 0 | 1060 | `10.6.10.0/24` | 732 | `172.16.15.0/27` | `172.16.15.1` | App route |
| [06](customers/06-pollution-plus.md) | 1 | 1061 | `10.6.20.0/24` | 271 | `10.2.14.0/27` | `10.2.14.1` | App route |
| [07](customers/07-climatechange-industries.md) | 0 | 1070 | `10.7.10.0/24` | 594 | `10.25.15.0/27` | `10.25.15.1` | App route |
| [07](customers/07-climatechange-industries.md) | 1 | 1071 | `10.7.20.0/24` | 824 | `168.10.14.0/27` | `168.10.14.1` | App route |
| [08](customers/08-probability-manufacturing.md) | 0 | 1080 | `10.8.10.0/24` | 222 | `10.25.12.0/27` | `10.25.12.1` | App route |
| [08](customers/08-probability-manufacturing.md) | 1 | 1081 | `10.8.20.0/24` | 830 | `69.4.15.0/27` | `69.4.15.1` | App route |
| [08](customers/08-probability-manufacturing.md) | 2 | 1082 | `10.8.30.0/24` | 676 | `10.25.13.0/27` | `10.25.13.1` | App route |
| [09](customers/09-counterfeit-goods-distribution.md) | 0 | 1090 | `10.9.10.0/24` | 995 | `48.13.15.0/27` | `48.13.15.1` | App route |
| [09](customers/09-counterfeit-goods-distribution.md) | 1 | 1091 | `10.9.20.0/24` | 582 | `69.2.15.0/27` | `69.2.15.1` | App route |
| [09](customers/09-counterfeit-goods-distribution.md) | 2 | 1092 | `10.9.30.0/24` | 683 | `59.107.13.0/27` | `59.107.13.1` | App route |
| [10](customers/10-madeep.md) | 0 | 1100 | `10.10.10.0/24` | 646 | `192.20.12.0/27` | `192.20.12.1` | App route |
| [10](customers/10-madeep.md) | 1 | 1101 | `10.10.20.0/24` | 364 | `69.4.13.0/27` | `69.4.13.1` | App route |
| [10](customers/10-madeep.md) | 2 | 1102 | `10.10.30.0/24` | 891 | `168.10.12.0/27` | `168.10.12.1` | Firewall IP |
| [11](customers/11-flat-earth-servers.md) | 0 | 1110 | `10.11.10.0/24` | 780 | `69.69.11.0/26` | `69.69.11.1` | App route |
| [11](customers/11-flat-earth-servers.md) | 1 | 1111 | `10.11.20.0/24` | 677 | `69.2.12.0/27` | `69.2.12.1` | App route |
| [11](customers/11-flat-earth-servers.md) | 2 | 1112 | `10.11.30.0/24` | 720 | `69.2.13.0/27` | `69.2.13.1` | App route |
| [12](customers/12-wealthtrack.md) | 0 | 1120 | `10.12.10.0/24` | 628 | `10.25.14.0/27` | `10.25.14.1` | Firewall IP |
| [12](customers/12-wealthtrack.md) | 1 | 1121 | `10.12.20.0/24` | 541 | `69.4.8.0/26` | `69.4.8.1` | App route |
| [12](customers/12-wealthtrack.md) | 2 | 1122 | `10.12.30.0/24` | 688 | `48.13.12.0/27` | `48.13.12.1` | App route |
| [12](customers/12-wealthtrack.md) | 3 | 1123 | `10.12.40.0/24` | 804 | `172.30.12.0/27` | `172.30.12.1` | App route |
| [13](customers/13-union-busters.md) | 0 | 1130 | `10.13.10.0/24` | 268 | `59.107.12.0/27` | `59.107.12.1` | App route |
| [13](customers/13-union-busters.md) | 1 | 1131 | `10.13.20.0/24` | 587 | `172.16.13.0/27` | `172.16.13.1` | App route |
| [13](customers/13-union-busters.md) | 2 | 1132 | `10.13.30.0/24` | 179 | `25.5.8.0/26` | `25.5.8.1` | App route |
| [13](customers/13-union-busters.md) | 3 | 1133 | `10.13.40.0/24` | 166 | `48.13.14.0/27` | `48.13.14.1` | App route |
| [14](customers/14-existential-crisis-cloud.md) | 0 | 1140 | `10.14.10.0/24` | 549 | `192.20.13.0/27` | `192.20.13.1` | App route |
| [14](customers/14-existential-crisis-cloud.md) | 1 | 1141 | `10.14.20.0/24` | 976 | `48.13.13.0/27` | `48.13.13.1` | App route |
| [14](customers/14-existential-crisis-cloud.md) | 2 | 1142 | `10.14.30.0/24` | 593 | `69.2.14.0/27` | `69.2.14.1` | App route |
| [14](customers/14-existential-crisis-cloud.md) | 3 | 1143 | `10.14.40.0/24` | 474 | `172.30.8.0/26` | `172.30.8.1` | App route |
| [15](customers/15-ludus.md) | 0 | 1150 | `10.15.10.0/24` | 698 | `59.107.6.0/25` | `59.107.6.1` | App route |
| [15](customers/15-ludus.md) | 1 | 1151 | `10.15.20.0/24` | 159 | `10.2.15.0/27` | `10.2.15.1` | App route |
| [15](customers/15-ludus.md) | 2 | 1152 | `10.15.30.0/24` | 753 | `25.5.12.0/27` | `25.5.12.1` | App route |
| [15](customers/15-ludus.md) | 3 | 1153 | `10.15.40.0/24` | 731 | `192.20.15.0/27` | `192.20.15.1` | App route |
| [16](customers/16-healthcare-denial.md) | 0 | 1160 | `10.16.10.0/24` | 612 | `172.16.9.0/26` | `172.16.9.1` | App route |
| [16](customers/16-healthcare-denial.md) | 1 | 1161 | `10.16.20.0/24` | 281 | `168.10.7.0/25` | `168.10.7.1` | App route |
| [16](customers/16-healthcare-denial.md) | 2 | 1162 | `10.16.30.0/24` | 913 | `172.30.11.0/26` | `172.30.11.1` | Firewall IP |
| [16](customers/16-healthcare-denial.md) | 3 | 1163 | `10.16.40.0/24` | 342 | `48.13.11.0/26` | `48.13.11.1` | App route |

For Flat Earth Servers, create VLAN **1111** as the new dedicated App 1 subnet. Route it to **677**. Keep 60,000 IOPS on the subnet credited by the request.

### Fourth subnet for Flat Earth Servers

For the [two storage racks](customers/11-flat-earth-servers.md#rack-diagrams), add a second App 1 source on VLAN **1113**, subnet `10.11.21.0/24`, gateway `10.11.21.1`. Target VLAN **677**, wall network `69.2.12.0/27`, wall gateway `69.2.12.1`. Test [one storage server](customers/11-flat-earth-servers.md#san-storage) before moving both groups. This optional route is separate from the 42 primary routes above.

## Additional SAN Ethernet subnets for Customers 12–14

These customers request storage for Apps 0 and 1. Keep the app's existing source and add one distinct source per storage pool where needed.

| Customer | SAN app | Source VLAN | Source subnet | Source gateway | Target VLAN |
| --- | --- | ---: | --- | --- | ---: |
| [12 · Wealth Track](customers/12-wealthtrack.md) | 0 | 1124 | `10.12.11.0/24` | `10.12.11.1` | 628 |
| 12 | 1 | 1125 | `10.12.21.0/24` | `10.12.21.1` | 541 |
| [13 · Union Busters](customers/13-union-busters.md) | 0 | 1134 | `10.13.11.0/24` | `10.13.11.1` | 268 |
| 13 | 1 | 1135 | `10.13.21.0/24` | `10.13.21.1` | 587 |
| [14 · Existential Crisis Cloud](customers/14-existential-crisis-cloud.md) | 0 | 1144 | `10.14.11.0/24` | `10.14.11.1` | 549 |
| 14 | 1 | 1145 | `10.14.21.0/24` | `10.14.21.1` | 976 |

Use /24 on the server side. These are optional proposals for **Ethernet NICs**, not SAN fabric VLANs. Each separate storage server IP must be unique; SAN links have no IP addresses. Confirm extra routes work in-game before deploying. Wealth Track App 0 still needs its Internet firewall route and TCP 443 rule; do not assume the separate storage route completes the firewall request.

## Move one server first

1. Create the source subnet on the router. Use an available VLAN and set the gateway.
2. Add the route to the correct wall VLAN. For Internet requests, complete the [firewall path](Requests.md#internet-access) first.
3. Move one compatible server into the new subnet. Assign a unique source IP, source mask and source gateway. Check that the intended app’s IOPS increases.
4. Move the remaining machines in batches. If the customer was already live, leave enough output online during the move.
5. Repeat the route check on the backup path. Test one link at a time and restore service between tests.

**Mask reference** · /24 = 255.255.255.0, /26 = 255.255.255.192, /27 = 255.255.255.224, /28 = 255.255.255.240. These examples use /24 on the server side even when the wall says /26, /27 or /28.

## Common mistakes

- **Overlapping ranges.** 10.2.10.0/24 and 10.2.13.0/27 occupy different third octets. Expanding the former to 10.2.0.0/16 would encompass the latter.
- **VLAN numbers that grow too fast.** Using the customer number times 1,000 reaches 5010 at customer 5. Keep proposed VLANs in the conventional 1–4094 range and check the game accepts them. The numbering scheme here uses ten per customer.
- **Wrong app on a multi-app wall.** Madeep’s storage belongs to App 1. Its firewall belongs to App 2. In the example, those routes target 364 and 891 respectively.
- **Extra location.** [Madeep’s optional second source](customers/10-madeep.md#separate-san-location) uses VLAN 1103. Confirm that both sources work before migrating a whole rack.
