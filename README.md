# Data Center · Player wiki

A field guide to Waseku’s **Data Center**. Start with the customer wall, size each app, then open the service request card. A green wall can still leave you with a 25% income penalty for each unfinished request.

**Scope** · The reference run covers the first sixteen customers. Numbers in the requirements table come from the right side of each app’s speed display. Customer order follows this run. Match by name and check your own wall before buying gear.

## Find a customer

[Browse all 34 logos, workload icons and app markers](Artwork.md)

Click a customer for compatible-server sizing examples, subnet and VLAN suggestions, and a plan for the next request. All figures in the four app columns are required IOPS.

| # | Customer | App 0 | App 1 | App 2 | App 3 | Total IOPS | Service requests seen |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 01 | [<img src="images/logos/01-bermuda-triangle-backup.webp" alt="Bermuda Triangle Backup" width="36">](images/logos/01-bermuda-triangle-backup.webp) [Bermuda Triangle Backup](customers/01-bermuda-triangle-backup.md) | 40,000 | — | — | — | 40,000 | None recorded |
| 02 | [<img src="images/logos/02-dad-joke-database.webp" alt="Dad Joke Database" width="36">](images/logos/02-dad-joke-database.webp) [Dad Joke Database](customers/02-dad-joke-database.md) | 80,000 | — | — | — | 80,000 | None recorded |
| 03 | [<img src="images/logos/03-ufo-download-station.webp" alt="UFO Download Station" width="36">](images/logos/03-ufo-download-station.webp) [UFO Download Station](customers/03-ufo-download-station.md) | 100,000 | — | — | — | 100,000 | App 0 · dedicated 50,000 IOPS |
| 04 | [<img src="images/logos/04-taxhaven-holdings.webp" alt="TaxHaven Holdings" width="36">](images/logos/04-taxhaven-holdings.webp) [TaxHaven Holdings](customers/04-taxhaven-holdings.md) | 120,000 | — | — | — | 120,000 | None recorded |
| 05 | [<img src="images/logos/05-fakenews-daily.webp" alt="FakeNews Daily" width="36">](images/logos/05-fakenews-daily.webp) [FakeNews Daily](customers/05-fakenews-daily.md) | 100,000 | 50,000 | — | — | 150,000 | App 0 · TCP 443 |
| 06 | [<img src="images/logos/06-pollution-plus.webp" alt="Pollution Plus" width="36">](images/logos/06-pollution-plus.webp) [Pollution Plus](customers/06-pollution-plus.md) | 100,000 | 70,000 | — | — | 170,000 | None recorded |
| 07 | [<img src="images/logos/07-climatechange-industries.webp" alt="ClimateChange Industries" width="36">](images/logos/07-climatechange-industries.webp) [ClimateChange Industries](customers/07-climatechange-industries.md) | 100,000 | 90,000 | — | — | 190,000 | App 1 · dedicated 45,000 IOPS |
| 08 | [<img src="images/logos/08-probability-manufacturing.webp" alt="Probability Manufacturing" width="36">](images/logos/08-probability-manufacturing.webp) [Probability Manufacturing](customers/08-probability-manufacturing.md) | 100,000 | 70,000 | 70,000 | — | 240,000 | None recorded |
| 09 | [<img src="images/logos/09-counterfeit-goods-distribution.webp" alt="Counterfeit Goods Distribution" width="36">](images/logos/09-counterfeit-goods-distribution.webp) [Counterfeit Goods Distribution](customers/09-counterfeit-goods-distribution.md) | 120,000 | 80,000 | 90,000 | — | 290,000 | App 1 · dedicated 40,000 IOPS |
| 10 | [<img src="images/logos/10-madeep.webp" alt="Madeep" width="36">](images/logos/10-madeep.webp) [Madeep](customers/10-madeep.md) | 140,000 | 100,000 | 110,000 | — | 350,000 | App 1 · 256 TB and App 2 · TCP 443 |
| 11 | [<img src="images/logos/11-flat-earth-servers.webp" alt="Flat Earth Servers" width="36">](images/logos/11-flat-earth-servers.webp) [Flat Earth Servers](customers/11-flat-earth-servers.md) | 160,000 | 120,000 | 130,000 | — | 410,000 | App 1 · dedicated 60,000 IOPS and 256 TB (both open) |
| 12 | [<img src="images/logos/12-wealthtrack.webp" alt="Wealth Track" width="36">](images/logos/12-wealthtrack.webp) [Wealth Track](customers/12-wealthtrack.md) | 100,000 | 200,000 | 80,000 | 100,000 | 480,000 | App 0 · TCP 443 and 256 TB; App 1 · 400 TB (all open) |
| 13 | [<img src="images/logos/13-union-busters.webp" alt="Union Busters" width="36">](images/logos/13-union-busters.webp) [Union Busters](customers/13-union-busters.md) | 100,000 | 100,000 | 250,000 | 100,000 | 550,000 | Apps 0 and 1 · 256 TB each (both open) |
| 14 | [<img src="images/logos/14-existential-crisis-cloud.webp" alt="Existential Crisis Cloud" width="36">](images/logos/14-existential-crisis-cloud.webp) [Existential Crisis Cloud](customers/14-existential-crisis-cloud.md) | 120,000 | 120,000 | 120,000 | 270,000 | 630,000 | Apps 0 and 1 · 256 TB each (both open) |
| 15 | [<img src="images/logos/15-ludus.webp" alt="Ludus" width="36">](images/logos/15-ludus.webp) [Ludus](customers/15-ludus.md) | 300,000 | 140,000 | 140,000 | 140,000 | 720,000 | App 3 · dedicated 70,000 IOPS (completed) |
| 16 | [<img src="images/logos/16-healthcare-denial.webp" alt="Healthcare Denial" width="36">](images/logos/16-healthcare-denial.webp) [Healthcare Denial](customers/16-healthcare-denial.md) | 160,000 | 320,000 | 160,000 | 160,000 | 800,000 | App 2 · TCP 443 (open) |

Together these 42 apps require **5,320,000 IOPS**. “None recorded” means no card was captured for that customer. Check your own request list for additional objectives.

## Plan the build

| Guide | What you can do with it |
| --- | --- |
| [Floor plan and racks](Floor-plan.md) | Find any position in the 16 × 32 grid, number the seven blocks and budget 47U racks. |
| [Customer connections and redundancy](Networking.md) | Choose SFP+ or QSFP, wire both paths and test a failed aggregation switch. |
| [Subnets and routes](Routing.md) | Look up all 42 primary app routes and adapt the example addresses to your save. |
| [Service request checklist](Requests.md) | See seven completed requests, ten open requests, the exact targets and how to diagnose a red check. |
| [SAN and storage](Storage.md) | Reproduce a 256 TB allocation, plan the drive purchase and cable two groups of eight servers or build a 256 TB maximum-density rack. |

## Read a customer wall

1. **Identify the app.** The yellow hexagon is App 0, the blue circle is App 1 and the magenta triangle is App 2 and the green square is App 3. The nearby icon identifies the workload. Match the server type to that icon.
2. **Read both speeds.** On a line showing 106,000 / 100,000 IOPS, the app has 6,000 spare. The large total above the ports combines all apps. One app’s surplus cannot cover another app’s deficit.
3. **Size each pool separately.** Divide required IOPS by the output of a compatible server and round up. For mixed hardware, add the actual contributions. Leave spare capacity if a failed server would put an app below its target.
4. **Record the customer VLAN, subnet and gateway for every app.** You choose your own server networks. The example wall values come from a single save. Whether they vary between saves is unconfirmed.
5. **Check the connection panel.** Customers 01–10 have SFP+ only. From customer 11 onward the reported layout is 16 SFP+ and 4 QSFP ports. Reserve the appropriate modules before connecting a new wall.
6. **Check both screens.** Confirm every app shows OK and every requested step is green. A storage request can remain incomplete even when all the requested space has been assigned.

## What the numbers mean

The customer walls, request results and storage readouts are observations from play. The VLAN scheme, cable colors, rack labels and port maps are suggested designs. Where a calculation depends on hardware behavior, the guide includes a way to test it. If a later version differs, record the version, customer, app, required value and final progress counter when submitting a correction.
