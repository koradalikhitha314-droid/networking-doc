# Day 16 – Spanning Tree Protocol (Part 2)

## Why Does STP Need Different Port States?

In Day 15, I learned how STP prevents Layer 2 loops by electing a Root Bridge, selecting Root Ports and Designated Ports, and blocking redundant paths.

But what happens when a blocked port needs to become active?

Can STP immediately change that port from Blocking to Forwarding?

No. If switches start forwarding traffic before the topology is stable, temporary Layer 2 loops can occur.

To prevent this, traditional STP uses four port states.

## Four STP Port States

Traditional STP (IEEE 802.1D) has four main port states:

1. Blocking
2. Listening
3. Learning
4. Forwarding

These states are divided into two categories:

**Stable states:**
- Blocking
- Forwarding

**Transitional states:**
- Listening
- Learning

### 1. Blocking State

The Blocking state is used by ports that are not selected to forward normal traffic.

For example, a non-designated port is placed into the Blocking state to prevent a Layer 2 loop.

In this state:

- It does not forward regular user traffic.
- It does not learn MAC addresses from regular traffic.
- It can receive and process STP BPDUs.
- It continues to monitor STP information.

#### Why Does a Blocking Port Receive BPDUs?

Suppose a port is blocking because another path is currently preferred.

If the active path fails, the blocking port may become part of the active topology.

To make that decision, the switch needs to receive STP information through BPDUs.

Therefore, a blocking port can receive BPDUs even though it does not forward regular traffic.

### 2. Listening State

When STP determines that a port should participate in the active topology, the port can enter the Listening state.

In this state:

- It can send and receive STP BPDUs.
- It participates in STP calculations.
- It does not forward regular user traffic.
- It does not learn MAC addresses from regular traffic.

The main purpose of this state is to give STP time to exchange information and ensure that the port can safely participate without creating a Layer 2 loop.

The default Listening duration is **15 seconds**.

### 3. Learning State

After the Listening state, the port enters the Learning state.

In this state:

- It can send and receive STP BPDUs.
- It can learn MAC addresses from incoming frames.
- It does not forward regular user traffic.

#### What Is the Difference Between Listening and Learning?

The main difference is MAC address learning.

- **Listening:** The switch processes STP information but does not learn MAC addresses from regular traffic.
- **Learning:** The switch starts building its MAC address table but still does not forward regular user traffic.

The default Learning duration is also **15 seconds**.

### 4. Forwarding State

After successfully passing through the Listening and Learning states, the port enters the Forwarding state.

In this state:

- It can send and receive regular network traffic.
- It can learn MAC addresses.
- It can send and receive STP BPDUs.

This is the normal operating state for Root Ports and Designated Ports in a stable traditional STP topology.

## Why Do We Need Listening and Learning States?

This is an important concept in STP.

Suppose three switches are connected in a triangle:

          SW1
         /   \
        /     \
      SW2-----SW3

Assume STP has blocked one redundant port.

Now imagine an active link fails. The previously blocked port may need to become part of the active topology.

If STP immediately changes that port from Blocking to Forwarding, switches may start forwarding traffic before the topology has completely stabilized.

This can temporarily create Layer 2 loops.

Therefore, traditional STP uses two transitional states.

**Listening State:**

STP exchanges and processes BPDUs and gives switches time to stabilize the topology before forwarding regular traffic.

**Learning State:**

The switch starts learning source MAC addresses and building its MAC address table before normal traffic forwarding begins.

So remember:

- **Listening** → Gives STP time to stabilize the topology.
- **Learning** → Prepares the MAC address table.
- **Forwarding** → Allows normal network communication.

## STP Port State Transition

During traditional STP convergence, a port that needs to become active may follow this transition:

    Blocking
       |
       | Topology changes
       ↓
    Listening (15 seconds)
       |
       ↓
    Learning (15 seconds)
       |
       ↓
    Forwarding

The two transitional states take:

**15 + 15 = 30 seconds**

This is based on the default Forward Delay timer in traditional STP.

**Note:** Not every port follows this complete sequence every time. It depends on the port's role and the topology event.

## STP Timers

Traditional STP uses three important timers:

1. Hello Timer
2. Max Age Timer
3. Forward Delay Timer

### 1. Hello Timer

The Hello Timer determines how frequently the Root Bridge generates configuration BPDUs.

The default Hello Time is:

**2 seconds**

In simple terms, the Root Bridge periodically sends STP information so that other switches can maintain an understanding of the topology.

Other switches receive and process this information and propagate it through the network as required.

**Important:** It is not accurate to say that every switch independently generates a configuration BPDU every two seconds. The Root Bridge originates the configuration BPDUs at the Hello interval.

### 2. Max Age Timer

The Max Age Timer determines how long received STP information can remain valid without being refreshed.

The default Max Age is:

**20 seconds**

For example:

1. SW2 receives STP information through its Root Port.
2. SW2 uses that information to understand the current topology.
3. If the expected BPDU information is not refreshed, the stored information eventually expires.
4. The switch reevaluates the affected STP topology and may select a different Root Port or change port roles and states.

**Important:** Max Age does not mean that the entire STP topology is automatically recalculated exactly 20 seconds after any missed BPDU. It determines when stored STP information becomes too old to be trusted.

### 3. Forward Delay Timer

The Forward Delay Timer controls how long a port stays in each of the following states:

- Listening = 15 seconds
- Learning = 15 seconds

The default Forward Delay is:

**15 seconds**

Therefore, in traditional STP, the transition through both states takes:

**15 + 15 = 30 seconds**

This delay gives STP time to process topology information before the port starts forwarding regular traffic.