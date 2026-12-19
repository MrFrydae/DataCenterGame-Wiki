# Floor plan and rack capacity

The regular floor grid has **16 rows of 32 rack positions**. A row runs along the 32 positions. Walking across the aisles takes you from row 1 to row 16.

| Area | Rows | Positions | Gross space with 47U racks |
| --- | ---: | ---: | ---: |
| First floor | 16 | 512 | 24,064U |
| Second floor | 16 | 512 | 24,064U |
| Both regular grids | 32 | 1,024 | 48,128U |

The reference layout also had 24 positions outside the regular grid, including the DMZ area. Keep these separate when budgeting ordinary compute space. The totals above describe the full layout. You may still need to unlock sections.

## Find a position in a row

Count seven blocks, with gaps between them. The sequence is **5 / 5 / 4 / 5 / 4 / 5 / 4**.

| Block | Racks in block | Positions along the row | Last position |
| ---: | ---: | --- | ---: |
| 1 | 5 | 01–05 | 05 |
| 2 | 5 | 06–10 | 10 |
| 3 | 4 | 11–14 | 14 |
| 4 | 5 | 15–19 | 19 |
| 5 | 4 | 20–23 | 23 |
| 6 | 5 | 24–28 | 28 |
| 7 | 4 | 29–32 | 32 |

Pick one end of the row as the starting point on both floors. Position 16 is block 4, rack 2. A 16-rack expansion will therefore finish partway through a block. Reserve 14 positions if you want to stop at the first three blocks.

## Label equipment before cabling

A useful community convention is **floor.row.block.rack.device**. The rack number restarts at 1 in each block. Use a device prefix so each device family can have its own sequence.

| Label | How to find it |
| --- | --- |
| Rack 1.5.7.4 | Floor 1, row 5, block 7, fourth rack. This is position 32. |
| Server 1.5.7.4.1 | Lowest server in that rack when counting servers from the bottom |
| SANSwitch 1.5.7.4.1 | Highest SAN switch when counting switches from the top |
| Shelf 1.5.7.4.2.6 | Shelf 2, bay 6 under a six-part bay labeling scheme |

Label the two physical paths A and B at both ends. For a wiring drawing that reads top to bottom, record the real server label beside each drawing number. A top-down diagram can reverse a bottom-up naming scheme.

## 47U layouts

| Layout | Equipment | Used | Free |
| --- | --- | ---: | ---: |
| Dense compute | 15 × 3U servers and two 1U switches | 47U | 0U |
| Larger compute | 6 × 7U servers and two 1U switches | 44U | 3U |
| Seven-position compute | 1 × 3U (5,000 IOPS) + 6 × 7U (12,000 IOPS) + two assumed 1U switches | 47U | 0U |
| Patched compute | 12 × 3U servers, two 1U switches and two 2U panels | 42U | 5U |
| Storage only | 15 × 3U shelves and two 1U SAN switches | 47U | 0U |
| Mixed storage and compute | 8 × 3U servers, two 3U shelves and two 1U SAN switches | 32U | 15U |

Two extra 1U Ethernet switches bring the mixed rack to 34U. The seven-position compute rack delivers 77,000 IOPS; count its position 1 from the top, then positions 2–7 downward. See the [Customer 13 allocation](customers/13-union-busters.md#compute-plan) for a worked rolling-position plan. Count the switch ports separately. A full 15-shelf rack using one cable from each shelf to each 16-port switch leaves only one free port per switch. That is a poor starting point for a large full-performance request.

## When space is still cheap

- Put the first A/B aggregation pair near the customer wall and leave room for a second pair.
- Leave a clear overhead route for the second set of customer cables. Run the backup to a different switch.
- Reserve two mixed racks or equivalent space for the first documented 256 TB request. Wait for the actual storage target before buying disks for a full row.
- Keep the patch panel labels, rack labels and router notes synchronized when moving a server.
