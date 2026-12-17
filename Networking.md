# Customer connections and redundancy

[Customer index](README.md) · [Floor plan](Floor-plan.md) · [Router settings](Routing.md) · [SAN fabric](Storage.md)

## Choose the wall connection first

| Customer number | Wall ports reported | What to prepare |
| --- | --- | --- |
| 01–10 | SFP+ only | SFP+ access switches, compatible modules and two routes out of the rack |
| 11 onward | 16 × SFP+ and 4 × QSFP | Reserve QSFP aggregation ports for high-capacity connections. SFP+ remains available. |

This is the customer-side connector layout. The uplinks from an access switch to aggregation can use QSFP even when the customer itself only has SFP+. Check what is unlocked and what the two ends of the proposed link accept before buying modules.

## A repeatable four-switch WAN group

Pair two SFP+ access switches with two 32-port QSFP aggregation switches. Give the same customer the same SFP+ position on both access switches. For example, wall 3 lands on S3 on both switches, one primary and one backup. Each access switch has a path to **both** aggregation switches.

```mermaid
flowchart TB
  W["Customer wall"] --> P["Primary SFP+ access"]
  W --> B["Backup SFP+ access"]
  P --> A["WAN aggregation A"]
  P --> D["WAN aggregation B"]
  B --> A
  B --> D
  A --> S["Spine A"]
  A --> T["Spine B"]
  D --> S
  D --> T
```

The diagram shows physical reachability. Configure and test the forwarding paths in your save. Parallel cables alone do not prove that a second path carries traffic.

### Port map

Use the first four rows for one link per switch pair. The remaining rows are optional parallel links. Check the game’s support for the chosen link configuration before adding them.

| Access switch | Port | Aggregation switch | Port |
| --- | --- | --- | ---: |
| Primary | Q1 | A | 29 |
| Primary | Q2 | B | 29 |
| Backup | Q1 | A | 30 |
| Backup | Q2 | B | 30 |
| Primary | Q3 | A | 31 |
| Primary | Q4 | B | 31 |
| Backup | Q3 | A | 32 |
| Backup | Q4 | B | 32 |

On each aggregation switch, reserve ports 1–4 for spine uplinks. A possible layout uses 1 and 3 toward Spine A, 2 and 4 toward Spine B. Give every link a distinct port on the receiving spine. Existing working uplinks can stay in place. Keep 5–28 available for other equipment and expansion.

On a compact four-port bank, the proposed numbering is Q1 above Q2 on the left and Q3 above Q4 on the right. Plug one cable in and verify its actual port ID in the switch interface before repeating a whole row.

### Server side

- Connect the two Ethernet jacks of each server to separate rack switches where available. Mirror the server port number across both switches.
- Run each rack switch upstream to an independent aggregation path. A shared switch between both paths remains a single point of failure.
- Keep router connections labeled separately from the WAN uplinks. Check that the source VLAN still reaches its intended app after either path is disconnected.
- Storage HBAs have their own connections. Keep the server’s Ethernet service online while adding SAN cables.

## Firewall placement

For a customer requesting Internet access, configure the router target IP toward the firewall and connect the firewall output to the Internet device. See the [rule examples](Requests.md#internet-access). A firewall connected somewhere on the spine still needs to be in the selected route.

For two providers, an optional arrangement uses firewalls A1/A2 for ISP A and B1/B2 for ISP B. Give the two members of each pair the same cluster IP, use a different cluster IP for the other pair, and connect the dedicated synchronization link within each pair. The game describes this as active/active. Check that both members have the required rule and that either surviving output reaches the Internet device. A working pair on one provider does not establish provider failover on its own.

## Cable colors

These are visual conventions. Use whatever colors are easiest to distinguish under your lighting.

| Link | Primary or A | Backup or B |
| --- | --- | --- |
| Customer input | Dark green | Purple |
| Server Ethernet | Blue | Red |
| Access to WAN aggregation | Yellow | Red |
| Router input | Dark pink | Light pink |
| ISP to firewall | Ice blue | Lilac |
| Storage shelf to SAN | Emerald #00C878 | Violet #A855F7 |
| HBA to SAN | Turquoise #00F5D4 | Lavender #D8B4FE |

## Test before copying

1. Save a test copy. Record the working app IOPS and green service checks.
2. Disable one access switch. Check every customer in that group and restore the switch.
3. Repeat with each aggregation switch, one at a time. If half the customers disappear, trace the backup customer feeds and both access-to-aggregation paths. Start with one affected wall.
4. Test the spine paths separately. If only Internet requests fail, inspect the firewall route and Internet output.
5. Restore both paths and confirm normal throughput. Record any reduction during failover so the next rack has enough spare bandwidth.
