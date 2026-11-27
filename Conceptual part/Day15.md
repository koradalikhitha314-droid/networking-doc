# Day 15- Spanning Tree Protocol (Part 1)

## Why do we need STP?

In a switched network, we may have redundant links between switches for backup. But these redundant links can create a Layer 2 loop.

For example, if switches are connected in a triangle, a broadcast frame can keep travelling between the switches again and again. This can cause a broadcast storm(simply again and again) and MAC address table instability, and eventually the network can become unusable.

STP (Spanning Tree Protocol) prevents these Layer 2 loops by logically blocking some redundant paths. The physical link is still connected, but STP stops the selected port from forwarding normal traffic. If the active path fails, STP can later use the redundant path.

## STP and BPDUs

STP is already supported by the operating system of the switch. The switches use **BPDUs (Bridge Protocol Data Units)** to exchange information with each other.

When STP starts, each switch can basically advertise:

> "I am SW1 and this is my Bridge ID."

Another switch also advertises its own Bridge ID. The switches compare this information with each other and determine which switch should become the Root Bridge.

The switch with the **lowest Bridge ID** becomes the Root Bridge.

The Bridge ID is based on the switch's **Bridge Priority and MAC Address**. Lower priority wins, and if the priority is the same, the lower MAC address wins.

So the basic idea is:

**Lowest Bridge ID → Root Bridge** 
(If bridge id is same then stp checks for lowest mac address and mac address is always unique right so again no tie breaker happens )


## Root Bridge

The Root Bridge is the main reference point for the STP topology. Once the Root Bridge is selected, every other switch needs to find its best path toward it.

In our topology, **SW3 is the Root Bridge**.

![alt text](STP1.png)

SW1 and SW2 are non-root switches, so they need to select their Root Ports based on the best path toward SW3.

## STP Cost

STP uses **cost** to decide which path is better.

The cost is associated with the **port/link speed**. Faster links have a lower STP cost, while slower links have a higher cost.

With the classic STP cost values used in this example:

| Port/Link Speed | STP Cost |
|---|---:|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

So a 1 Gbps link has a cost of 4.

When a switch has multiple paths toward the Root Bridge, it adds the costs of the links along the path. The path with the **lowest total cost** is preferred.

## Selecting the Root Port using Cost

A **Root Port** is the port on a non-root switch that provides the best path toward the Root Bridge.

Each non-root switch has one Root Port. The Root Bridge itself does not have a Root Port.

Look at SW2 in our topology. SW2 has two possible paths to reach the Root Bridge SW3.

**Path 1:**

SW2 → SW3

The link is 1 Gbps, so the cost is 4.

Therefore:

`Path 1 = 4`

**Path 2:**

SW2 → SW1 → SW3

The first link has a cost of 4 and the second link also has a cost of 4.

Therefore:

`Path 2 = 4 + 4 = 8`

Now STP compares the total costs:

`Path 1 = 4`

`Path 2 = 8`

Since 4 is lower than 8, Path 1 is preferred.

Therefore, SW2 selects **Gi0/2** as its Root Port.

So remember:

**Lowest Root Path Cost → Root Port**

## What if the Root Path Cost is tied?

Sometimes two paths toward the Root Bridge can have the same total cost.

For example:

`Path 1 = 8`

`Path 2 = 8`

Now STP cannot decide using cost because both paths have the same cost. So it uses tie-breakers.

The next thing STP checks is the **Bridge ID of the neighboring switch**.

The path through the neighbor with the lower Bridge ID is preferred.

The Bridge ID is based on:

`Bridge Priority + MAC Address`

So if the neighboring switches have the same priority, STP compares their MAC addresses. The neighbor with the lower MAC address wins.

If the Neighbor Bridge ID is also tied, STP uses the **Port ID** as the next tie-breaker.

So the Root Port selection order is:

**1. Lowest Root Path Cost**

↓

**2. Lowest Neighbor Bridge ID**

↓

**3. Lowest Neighbor Port ID**

## Designated Port

After Root Bridge and Root Port selection, STP also needs to decide which port will be the **Designated Port** on each network segment.

The Designated Port is the port that has the best path toward the Root Bridge for that segment. The Designated Port is allowed to forward traffic.

To select the Designated Port, STP first compares the **Root Path Cost** of the switches connected to that segment.

The switch with the **lower Root Path Cost** becomes the Designated Port side.

If the Root Path Cost is tied, STP compares the **Bridge ID**. The switch with the lower Bridge ID wins.

If the Bridge ID is also tied, the **Port ID** is used as the next tie-breaker.

So the simplified Designated Port selection is:

**Lowest Root Path Cost → Designated Port**

If tied:

**Lowest Bridge ID → Designated Port**

If still tied:

**Lowest Port ID → Designated Port**

All active ports on the Root Bridge are Designated Ports because the Root Bridge has a Root Path Cost of 0.

## Blocking the Redundant Path

After STP selects the Root Bridge, Root Ports, and Designated Ports, there can still be a redundant path that would create a loop.

STP places the unnecessary port into a **blocking/non-designated role**.

The port is not physically disconnected. The link is still there, but the port does not forward normal traffic.

This gives us a loop-free Layer 2 topology while still keeping the redundant link available as a backup.

The main goal of STP is to create a **loop-free Layer 2 topology** while keeping redundant links available for backup.