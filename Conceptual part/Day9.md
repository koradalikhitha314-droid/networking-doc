## Static Routing

# 1. What is Static Routing?

Static routing is a method where a network administrator manually configures a route on a router to tell it how to reach a remote network.

A router automatically knows its directly connected networks, but it does not automatically know every remote network unless routes are learned through a routing protocol or manually configured.

# image..
  ![alt text](StaticRouting.png)
BY taking above image as example

R1 knows 192.168.1.0/24 because it is directly connected.

If R1 doesn't have a route to 192.168.4.0/24, the administrator can manually configure one:
 # : R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3

Meaning:"To reach 192.168.4.0/24, forward the packet to the next-hop router 192.168.13.3."

# 2. Static Route Syntax
Using next-hop IP
ip route <destination-network> <subnet-mask> <next-hop-IP>

Example:ip route 192.168.1.0 255.255.255.0 192.168.34.3

Here:
192.168.1.0 → destination network
255.255.255.0 → subnet mask
192.168.34.3 → next-hop router

The route appears in the routing table as:S 192.168.1.0/24 [1/0] via 192.168.34.3
S = Static route.

# 3. Static Route Using an Exit Interface

Instead of specifying the next-hop IP, we can specify the exit interface.

ip route <destination-network> <subnet-mask> <exit-interface>

Example:

ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0

This tells the router:"Send traffic for 192.168.1.0/24 out of GigabitEthernet0/0."

# 4. Static Route Using Both

You can specify both the exit interface and next-hop IP:

ip route <destination> <mask> <exit-interface> <next-hop-IP>

Example:ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0 192.168.34.3

This tells the router:"To reach 192.168.1.0/24, use this exit interface and forward toward next-hop 192.168.34.3."

For Ethernet networks, specifying the next-hop IP avoids the problem of trying to ARP for every remote destination.

# 5. What Actually Happens When a Packet Arrives?

Suppose:

PC1                         R1
192.168.1.10 ------192.168.1.1-------R3 / Next Hop 192.168.13.3
PC1 wants to send a packet to a remote network.

** Step 1 — PC1 Determines the Destination is Remote

PC1 compares the destination IP with its own network using the subnet mask.

If the destination is not in the local network, PC1 sends the packet to its default gateway (R1).

** Step 2 — PC1 Finds R1's MAC Address

PC1 knows R1's IP address:

192.168.1.1

but it needs R1's MAC address to create the Ethernet frame.

So PC1 sends an ARP Request:

# ->"Who has 192.168.1.1?" #

The ARP Request is carried inside an Ethernet frame and sent as a broadcast.

The switch floods the broadcast within the VLAN, and R1 receives it.

R1 then sends an ARP Reply containing its MAC address.

Now PC1 can create an Ethernet frame addressed to R1's MAC address and send the packet to the router.

# 6. R1 Receives the Ethernet Frame

Now this is where Layer 2 and Layer 3 work together.

R1 removes the Layer 2 Ethernet header/trailer and examines the Layer 3 IP packet.

For example:

Source IP:      192.168.1.10
Destination IP: 192.168.4.10

The router now asks:

"Where should I send a packet destined for 192.168.4.10?"

It checks its routing table.

# 7. Layer 3 Makes the Routing Decision

Suppose R1 has:

S 192.168.4.0/24 via 192.168.13.3

R1 determines:

Destination = 192.168.4.10


192.168.4.10 belongs to
192.168.4.0/24


Therefore:
Use route → 192.168.4.0/24
Next hop → 192.168.13.3

This is the Layer 3 routing decision.
# 8. Then Layer 2 Happens Again

This is very important:The IP packet generally keeps its source and destination IP addresses while traveling through routers, but the Layer 2 frame is rebuilt for each hop.

R1 needs to send the packet to R3.

R1 therefore needs:

R3 IP: 192.168.13.3
R3 MAC address

If R1 doesn't already know the MAC, it uses ARP:R1 → ARP Request
                                                   "Who has 192.168.13.3?"

R3 replies with its MAC.

R1 can now create a new Ethernet frame.Then R1 sends it to R3.

This Layer 2 rewriting happens at every router hop. Cisco describes the forwarding process as determining the exit interface and rewriting/reconstructing the Layer 2 frame for the next hop.

# 9. Default Route

A router doesn't need a specific route for every possible Internet destination.

Instead, we can configure a default route.

ip route 0.0.0.0 0.0.0.0 <next-hop>

Example:

ip route 0.0.0.0 0.0.0.0 192.168.13.3
Meaning
0.0.0.0/0

represents all IPv4 destinations.

So the meaning is:

"If you don't have a more specific route for the destination, send the packet to this next hop."