# Madeep’s 256 TB storage request

[Customer page](customers/10-madeep.md) · [Request checklist](Requests.md) · [Floor plan](Floor-plan.md)

**Confirmed result** · The App 1 request reached **256 TB / 256 TB at full performance with 16 servers**. App 2 has a separate Internet request. A storage shelf lists servers it can reach, so confirm each one belongs to Madeep’s blue App 1 before assigning space.

The design below uses two identical groups of eight servers. Each group needs 128 TB. Keep the existing compute servers if they have HBA slots. Long SAN cables can connect them to a separate storage rack. For a compact build, place the switches and shelves between the two banks of servers.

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

For a protected shelf of equal-size drives with those settings, calculate **(disk count − 2) × disk size × 2.5**. Do not apply this shortcut below six drives or assume it holds for mixed sizes. Check the shelf readout before ordering four sets.

| Disk size | Unit price | Drives per shelf | Effective TB | Cost for four shelves | Evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| 480 GB | $400 | 16 | 16.8 | $25,600 | Estimate, insufficient |
| 960 GB | $900 | 16 | 33.6 | $57,600 | Estimate, insufficient |
| 1.92 TB | $2,000 | 16 | 67.2 | $128,000 | Estimate, no free bays |
| 3.84 TB | $4,500 | 9 | 67.2 | $162,000 | Estimate, 3.2 TB spare |
| **3.84 TB** | **$4,500** | **10** | **76.8** | **$180,000** | **Observed, six free bays** |
| 7.68 TB | $11,000 | 6 | 76.8 | $264,000 | Observed, ten free bays |

For ten 3.84 TB disks, the observed shelf had 38.4 TB raw, 7.68 TB reserved, 30.72 TB usable and 76.8 TB effective. Assigning 64 TB used 25.6 TB physically and left 12.8 TB effective free. Across four such shelves, 307.2 TB effective gives 51.2 TB of headroom.

## Wire one group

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

## Assign the space

1. Install an HBA in each server’s expansion slot. Keep the RJ45 Ethernet jacks on the compute network. Power on the shelves and switches.
2. On each shelf, look for all eight intended servers. Check both paths on the performance screen. If only one server is missing, check that server’s HBA before rewiring a shelf.
3. Assign **8 TB to each of the eight servers on each shelf in its group**. If the field uses decimal GB, enter 8,000 and confirm it displays 8 TB. Assignments are per shelf and server, never per cable.
4. Check the totals below. Verify the first group before buying the second set of disks.

| Shelf | Server list | Per listed server | Shelf total |
| --- | --- | ---: | ---: |
| 01 | 01–08 | 8 TB | 64 TB |
| 02 | 01–08 | 8 TB | 64 TB |
| 03 | 09–16 | 8 TB | 64 TB |
| 04 | 09–16 | 8 TB | 64 TB |

The first two shelves give each server 8 + 8 = 16 TB. The other group repeats that split. At the request screen, look for 128 TB at full performance after one group and **256 TB on 16 servers** after both. Check the wall’s 100,000 App 1 IOPS separately.

## Performance and failure tests

The service card gives 32 TB at full performance for a 32 Gbit/s HBA. Eight servers at 32 TB is a theoretical minimum if both paths contribute fully. The 16-server plan assigns 16 TB per server so a single 16 Gbit/s port can carry the intended load, provided the rest of the path also has capacity.

In the working example, the same server showed **8 / 32 Gbit/s (2 paths)** on one shelf and **8 / 24 Gbit/s (2 paths)** on the other. Both displayed enough speed for 8 TB. Shared bandwidth could explain the difference. The screens alone do not establish how the game schedules paths.

- **Assigned space is high but progress is low.** Check the app, HBA, number of paths and per-server performance. Buying more disks will not fix a saturated path.
- **One path disappears.** Trace the two HBA cables to different switches, then check the shelf’s links to both switches.
- **Before claiming redundancy**, test on a copy of the save. Disable A1, check that the first group still contributes 128 TB, restore A1 and repeat for B1. Repeat for the second group. A surviving switch needs to carry 128 Gbit/s of demand, including 64 Gbit/s from each shelf. This failover result has not been verified.
- **A whole shelf goes offline.** Each affected server loses access to the 8 TB assigned from that shelf. N+2 protects disks within a shelf. Splitting allocations across shelves does not create a replica.
