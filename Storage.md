# Madeep’s 256 TB storage request

[Customer page](customers/10-madeep.md) · [Request checklist](Requests.md) · [Floor plan](Floor-plan.md)

**Confirmed result** · The App 1 request reached **256 TB / 256 TB at full performance with 16 servers**. App 2 has a separate Internet request. A storage shelf lists servers it can reach, so confirm each one belongs to Madeep’s blue App 1 before assigning space.

The design below uses two identical groups of eight servers. Each group needs 128 TB. Keep the existing compute servers if they have HBA slots. Long SAN cables can connect them to a separate storage rack. For a compact build, place the switches and shelves between the two banks of servers.

[Shelf settings](#shelf-settings) · [Wiring overview](#wire-one-group) · [Rack diagrams](#rack-diagrams) · [Allocation screens](#allocation-screens) · [Failover test](#performance-and-failure-tests) · [Maximum-density 256 TB rack](#maximum-density-256-tb-san-rack)

## SAN limits from the in-game tutorial

Storage requests can start with customer 10. Check the requested app before buying hardware. Only **System X and RISC** servers accept an HBA, with one card per server. Keep each server powered on and assigned to the correct customer and app network.

| Component | Ports | Full-performance limit |
| --- | --- | --- |
| Server HBA | 2 × 16 Gbit/s | 16 TB on one path, up to 32 TB on two |
| SAN switch | 16 × 32 Gbit/s | Each link runs at the slower endpoint’s speed |
| Storage shelf | 8 × 32 Gbit/s | Up to 256 TB across all eight links |

Use fiber directly without SFP modules. Dedicate each patch-panel pair to either SAN or LAN. If you trunk links between SAN switches, all selected ports must lead to the same peer switch. Keep the two independent paths in this build separate.

The game budgets 1 Gbit/s for each assigned TB and splits traffic evenly across paths. A busy path can limit the server even when the other path has spare bandwidth. A saturated server drops out of the full-performance count.

## Shopping list

| Equipment | One group | Both groups |
| --- | ---: | ---: |
| App 1 servers with HBA slots | 8 | 16 |
| Dual-port 16 Gbit/s per port HBAs | 8 | 16 |
| 16-port SAN switches | 2 | 4 |
| 16-bay storage shelves | 2 | 4 |
| 3.84 TB disks at ten per shelf | 20 | 40 |
| Shelf-to-switch cables | 16 | 32 |
| Server-to-switch cables | 16 | 32 |

Allow 8U per group for the two 3U shelves and two 1U SAN switches. If eight 3U servers share the rack, that is 32U in total before Ethernet switches. The 40 disks alone cost **$180,000** at the observed shop price.

## Buy by effective capacity

The shelf screen distinguishes raw disk space, protection, usable capacity, and effective capacity after data reduction. With four 7.68 TB drives the screen reported 30.72 TB, no protection and no data reduction. At six matching drives it enabled N+2 distributed parity and 2.5× reduction.

For a protected shelf of equal-size drives with those settings, calculate **(disk count − 2) × disk size × 2.5**. For mixed sizes, subtract the capacity of the two largest disks from raw capacity before multiplying by 2.5. The tutorial’s full shelf of sixteen 7.68 TB drives offers 268.8 TB effective, but only 256 TB can run at full speed. Check the shelf readout before ordering four sets.

| Disk size | Unit price | Drives per shelf | Effective TB | Cost for four shelves | Evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| 480 GB | $400 | 16 | 16.8 | $25,600 | Estimate, insufficient |
| 960 GB | $900 | 16 | 33.6 | $57,600 | Estimate, insufficient |
| 1.92 TB | $2,000 | 16 | 67.2 | $128,000 | Estimate, no free bays |
| 3.84 TB | $4,500 | 9 | 67.2 | $162,000 | Estimate, 3.2 TB spare |
| **3.84 TB** | **$4,500** | **10** | **76.8** | **$180,000** | **Observed, six free bays** |
| 7.68 TB | $11,000 | 6 | 76.8 | $264,000 | Observed, ten free bays |

For ten 3.84 TB disks, the observed shelf had 38.4 TB raw, 7.68 TB reserved, 30.72 TB usable and 76.8 TB effective. Assigning 64 TB used 25.6 TB physically and left 12.8 TB effective free. Across four such shelves, 307.2 TB effective gives 51.2 TB of headroom.

## Shelf settings

Compare the **same 7.68 TB disk size** at four and six drives. The extra two drives enable protection and data reduction. The ten-drive example [below](#allocation-screens) uses smaller 3.84 TB disks.

### Four drives · before protection

The shelf has 30.72 TB raw and effective. The protection line says six disks are required. With data reduction off, the shelf cannot yet supply the planned 64 TB.

![Four 7.68 TB disks with no protection, data reduction off and 30.72 TB effective](images/san/four-disks.webp)

### Six drives · N+2 active

Check for 15.36 TB reserved for protection and 30.72 TB usable. With 2.5× data reduction, the effective figure rises to **76.8 TB**. At this point all eight servers are visible and their assignments are still zero.

![Six 7.68 TB disks with N+2 distributed parity and eight servers awaiting assignments](images/san/six-disks.webp)

## Wire one group

Each line represents one fiber. Follow the left side for A and the right side for B. Switch ports **01–08** go to the two shelves. Ports **09–16** go to server HBAs. All eight servers in a group can reach both shelves. You choose the storage assignments separately.

![Both SAN groups showing all 64 links from four shelves through four switches to 16 dual-port servers](images/san/overview.png)

[Open the full-size overview](images/san/overview.png) · [Print the overview](images/san/overview.pdf)

Use A1 and B1 for the first group, A2 and B2 for the second. The following table reads **top to bottom** in the rack. Server numbers are diagram positions. Write down the real labels if you count servers from the bottom.

| Position | Group 1 | Group 2 |
| --- | --- | --- |
| Top four servers | 01–04 | 09–12 |
| Upper switch | A1 | A2 |
| Upper shelf | 01 | 03 |
| Lower shelf | 02 | 04 |
| Lower switch | B1 | B2 |
| Bottom four servers | 05–08 | 13–16 |

```mermaid
flowchart TB
  S1["Upper shelf"] -->|"P1–P4"| A["Switch A"]
  S1 -->|"P5–P8"| B["Switch B"]
  S2["Lower shelf"] -->|"P1–P4"| A
  S2 -->|"P5–P8"| B
  A -->|"09–16"| HA["Left HBA ports"]
  B -->|"09–16"| HB["Right HBA ports"]
  HA --> H["Same eight App 1 servers"]
  HB --> H
```

Number shelf ports down each column, then move right. The top row reads 1, 3, 5, 7 and the bottom reads 2, 4, 6, 8. This is a wiring convention. Confirm switch IDs against the numbered configuration screen. For this build **leave the two switches independent**. The Create ISL Trunk button is for inter-switch links.

<details>
<summary>In-game SAN switch menu and port numbering</summary>

The menu pairs odd IDs on the left with even IDs on the right. The rack drawings show the same pairs vertically. Check the first cable against the remote device name before connecting the rest. This screenshot shows the empty switch before wiring.

![Empty 16-port SAN switch menu with odd and even port columns and the two ISL trunk controls](images/san/switch-ports.webp)

</details>

| Switch port | A cable | B cable | Group 1 endpoint | Group 2 endpoint |
| ---: | --- | --- | --- | --- |
| 01 | P1 | P5 | Shelf 01 | Shelf 03 |
| 02 | P2 | P6 | Shelf 01 | Shelf 03 |
| 03 | P3 | P7 | Shelf 01 | Shelf 03 |
| 04 | P4 | P8 | Shelf 01 | Shelf 03 |
| 05 | P1 | P5 | Shelf 02 | Shelf 04 |
| 06 | P2 | P6 | Shelf 02 | Shelf 04 |
| 07 | P3 | P7 | Shelf 02 | Shelf 04 |
| 08 | P4 | P8 | Shelf 02 | Shelf 04 |
| 09 | Left HBA | Right HBA | Server 01 | Server 09 |
| 10 | Left HBA | Right HBA | Server 02 | Server 10 |
| 11 | Left HBA | Right HBA | Server 03 | Server 11 |
| 12 | Left HBA | Right HBA | Server 04 | Server 12 |
| 13 | Left HBA | Right HBA | Server 05 | Server 13 |
| 14 | Left HBA | Right HBA | Server 06 | Server 14 |
| 15 | Left HBA | Right HBA | Server 07 | Server 15 |
| 16 | Left HBA | Right HBA | Server 08 | Server 16 |

## Rack diagrams

Building Customer 11? Use the [Flat Earth Servers rack diagrams](customers/11-flat-earth-servers.md#rack-diagrams) for VLAN 1113 and the matching server addresses.

Each rack uses **32 fibers**. Connect each server’s left HBA port to switch A and its right HBA port to switch B. Leave the two switches independent. The small dark Ethernet jacks beside the HBA stay on the compute network.

Read each tag as **switch / port**. For example, server 01 connects to A1 / 09 and B1 / 09. Server 09 starts the second rack at A2 / 09 and B2 / 09. Both racks use the [same port map](#wire-one-group).

**The SRV labels show one way to allocate space.** Each shelf supplies 16 TB to four servers in these drawings. The [completed example](#allocation-screens) instead assigns 8 TB to all eight servers from each shelf. Both use the same cables. [Choose one allocation](#assign-the-space) before entering values.

### Group 1 · servers 01–08

[Open Group 1 at full size](images/san/madeep-group-1.webp) · A1 and B1 · 128 TB

![Group 1 rack with servers 01–04 above A1 and 05–08 below B1. Shelf 01 is labeled for servers 01–04 and shelf 02 for servers 05–08.](images/san/madeep-group-1.webp)

### Group 2 · servers 09–16

[Open Group 2 at full size](images/san/madeep-group-2.webp) · A2 and B2 · 128 TB

![Group 2 rack with servers 09–12 above A2 and 13–16 below B2. Shelf 03 is labeled for servers 09–12 and shelf 04 for servers 13–16.](images/san/madeep-group-2.webp)

## Assign the space

Install one HBA per server and power on the equipment. Each shelf should list all eight servers in its group, even when only four receive storage. Check for two paths per server before assigning space.

Choose **one column** for all four shelves. Each row totals 64 TB. Leave unlisted servers at zero on that shelf.

| Shelf | Rack drawings · 16 TB each | Completed setup · 8 TB each |
| --- | --- | --- |
| 01 | Servers 01–04 | Servers 01–08 |
| 02 | Servers 05–08 | Servers 01–08 |
| 03 | Servers 09–12 | Servers 09–16 |
| 04 | Servers 13–16 | Servers 09–16 |

For example, server 05 receives **16 TB from shelf 02** in the rack drawing. In the completed setup it receives **8 TB from shelf 01 and 8 TB from shelf 02**. Enter the amount once per server on each selected shelf. The two HBA cables carry that allocation together.

For the completed setup, use the [Group 1 drawing](images/san/rack-1.png), [Group 2 drawing](images/san/rack-2.png) or [printable rack pair](images/san/rack.pdf) with eight-server shelf labels.

Check the request for **128 TB at full performance** after the first group and **256 TB on 16 servers** after both. Only the split allocation has been verified here. Check App 1’s 100,000 IOPS requirement separately.

## Allocation screens

Both ten-drive shelves list the same eight servers. Each row reads **8 TB**, so each shelf has **64 TB assigned** and **12.8 TB free**. The selected server appears at the top of both lists. Check its name before comparing the performance lines.

### First shelf · 8 / 32 Gbit/s

![First shelf with ten 3.84 TB disks, 64 TB assigned, and server 1.5.7.4.4 showing 8 of 32 Gbit/s on two paths](images/san/shelf-a.webp)

### Second shelf · 8 / 24 Gbit/s

![Second shelf with the same eight allocations and server 1.5.7.4.4 showing 8 of 24 Gbit/s on two paths](images/san/shelf-b.webp)

After both groups are configured, compare the [completed Madeep request](customers/10-madeep.md#app-1-storage) with your own service screen.

## Performance and failure tests

The service card gives 32 TB at full performance for a 32 Gbit/s HBA. Eight servers at 32 TB is a theoretical minimum if both paths contribute fully. The 16-server plan assigns 16 TB per server so a single 16 Gbit/s port can carry the intended load, provided the rest of the path also has capacity.

In the working example, the same server showed **8 / 32 Gbit/s (2 paths)** on one shelf and **8 / 24 Gbit/s (2 paths)** on the other. Both displayed enough speed for 8 TB. Shared bandwidth could explain the difference. The screens alone do not establish how the game schedules paths.

- **Assigned space is high but progress is low.** Check the app, HBA, number of paths and per-server performance. Buying more disks will not fix a saturated path.
- **One path disappears.** Trace the two HBA cables to different switches, then check the shelf’s links to both switches.
- **Before claiming redundancy**, test on a copy of the save. Disable A1, check that the first group still contributes 128 TB, restore A1 and repeat for B1. Repeat for the second group. A surviving switch needs to carry 128 Gbit/s of demand, including 64 Gbit/s from each shelf. This failover result has not been verified.
- **A whole shelf goes offline.** With the split allocation, eight servers each lose access to 8 TB. With the four-server allocation, four servers each lose access to 16 TB. N+2 protects disks within a shelf. Splitting allocations across shelves does not create a replica.

## Earlier compact designs

<details>
<summary>Alternative diagrams for 32 TB per server</summary>

These layouts assume both 16 Gbit/s ports contribute enough bandwidth simultaneously and each shelf can supply 128 TB. They were not verified at full performance. A single surviving 16 Gbit/s port cannot sustain 32 TB under the service card’s bandwidth rule. Use the [16-server layout](#wire-one-group) for the 8 TB per shelf allocations shown above.

### Four servers and one shelf

This covers half the request at the proposed allocation. The unused switch ports are reserved for the next four servers and the second shelf.

![Alternative one-shelf plan with four 32 TB server assignments and eight spare ports on each switch](images/san/alternative-four.png)

### Eight servers and two shelves

This expands the previous plan to 256 TB on paper. It uses both paths for throughput and leaves no bandwidth margin for losing one HBA port.

![Alternative eight-server design with two 128 TB shelves and two switches](images/san/alternative-eight.png)

</details>

## Maximum-density 256 TB SAN rack

The current player design uses eight servers with dual-port 16 Gbit/s HBAs, two independent 16-port SAN switches, two 16-bay shelves, and two top-of-rack Ethernet switches. **256 TB at full performance is the theoretical rack maximum with both SAN paths active.** It is not a single-fabric full-performance design. The earlier 128 TB rack assigns 16 TB per server to leave enough HBA bandwidth on one surviving path.

### SAN wiring diagram

![Port map showing eight servers with left and right HBA links, two switches and both shelves with all eight ports connected](images/san/max-density/wiring.svg)

[Open the full-size wiring diagram](images/san/max-density/wiring.svg). The labels show each remote switch/port ID, not a physical cable joining the switches. Connect as follows:

| Endpoint | Fabric A | Fabric B |
| --- | --- | --- |
| Upper shelf | P1, P2, P3, P4 → A01–A04 | P5, P6, P7, P8 → B01–B04 |
| Lower shelf | P1, P2, P3, P4 → A05–A08 | P5, P6, P7, P8 → B05–B08 |
| Servers 1–8, top-down | Left HBA → A09–A16 | Right HBA → B09–B16 |

32 SAN fibers total: 16 shelf cables and 16 HBA cables. Keep the two SAN switches independent. Each switch has all 16 ports used (eight to shelves, eight to servers). Each shelf uses four links to each fabric; the 32 Gbit/s shelf links leave sufficient nominal shelf-side bandwidth for the 128 TB allocation. Each server's two HBA paths sum to 32 Gbit/s. The game may reduce credited storage if path scheduling differs, so test the full-performance counter.

### Capacity and allocation

![Drive protection math and per-server allocation for the fully populated two-shelf rack](images/san/max-density/capacity.svg)

[Open the full-size capacity diagram](images/san/max-density/capacity.svg).

| Per shelf | Capacity |
| --- | ---: |
| 16 × 3.84 TB raw | 61.44 TB |
| N+2 parity reserve | 7.68 TB |
| Usable after parity | 53.76 TB |
| Effective (2.5× reduction) | 134.4 TB |
| Assigned (8 servers × 16 TB) | 128 TB |
| Unassigned effective | 6.4 TB |

**Every server gets 16 TB from Shelf 1 plus 16 TB from Shelf 2 = 32 TB.** This is a 256 TB assigned rack with 268.8 TB effective capacity and 12.8 TB effective headroom. Both shelves must participate. Do not assign 32 TB per server per shelf; that would demand 64 TB per HBA. With a single 16 Gbit/s HBA port left, a 32 TB assignment is no longer within the full-performance bandwidth budget. Do not expect a 128 TB request counter automatically while the 32 TB assignments remain.

Using 9 × 7.68 TB disks per shelf also calculates to 134.4 TB effective, but 16 × 3.84 TB is cheaper at the documented shop prices ($72,000 vs $99,000 per shelf). Protection covers two disk failures, not losing a whole shelf or fabric.

### Separate Ethernet wiring

![Both top-of-rack Ethernet switches with ports 1–8 for servers, 9–14 reserved, port 15 yellow and port 16 red for cross-uplinks](images/san/max-density/lan.svg)

[Open the Ethernet diagram](images/san/max-density/lan.svg). The left switch is primary (P), the right secondary (S). Cable the same eight server Ethernet NIC pairs to P1–P8 and S1–S8. Cross-fabric uplinks from both switches: P15 and S15 are yellow to the left/primary aggregation; P16 and S16 are red to the right/secondary aggregation. These are Ethernet ports, not SAN HBA ports. Keep the two physical storage networks independent; assign the SAN servers' Ethernet interfaces to the correct customer app subnet. Validate the Ethernet topology against the chosen aggregation switch configuration; the port IDs here are a proposed convention.

### Customer deployments

| Request | Full 256 TB rack(s) | Partial rack | Total |
| --- | ---: | ---: | ---: |
| [12 · Wealth Track SystemX](customers/12-wealthtrack.md#storage-requests) | 1 | 0 | 256 TB |
| [12 · Wealth Track RISC](customers/12-wealthtrack.md#storage-requests) | 1 | 144 TB | 400 TB |
| [13 · Union Busters SystemX](customers/13-union-busters.md#app-0-and-app-1-storage) | 1 | 0 | 256 TB |
| [13 · Union Busters RISC](customers/13-union-busters.md#app-0-and-app-1-storage) | 1 | 0 | 256 TB |
| [14 · Existential Crisis Cloud SystemX](customers/14-existential-crisis-cloud.md#app-0-and-app-1-storage) | 1 | 0 | 256 TB |
| [14 · Existential Crisis Cloud RISC](customers/14-existential-crisis-cloud.md#app-0-and-app-1-storage) | 1 | 0 | 256 TB |

For 144 TB in a partially used second rack: put 32 TB on four servers and 16 TB on a fifth; split each allocation equally across the two shelves. Leave the remaining three servers unassigned. A complete 400 TB request therefore uses 13 servers with assigned storage. Check app membership, path utilization and the full-performance counter after every assignment. If full performance on loss of one fabric matters, use the conservative 16 TB/server rack design instead.
