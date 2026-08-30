## Routing..

# What is Routing?

Routing is the process of determining the best path for a packet to travel from its source network to its destination network.

Simply, routing is determining where a packet should go and which path it should take to reach its destination.

Routers perform routing using the destination IP address of the packet.

# Routing Table

Just like a switch maintains a MAC address table to determine where to forward Ethernet frames, a router maintains a routing table to determine where to forward IP packets.

A routing table contains information about reachable networks and how to reach them.

For example:

Destination Network    Next Hop       Interface
192.168.2.0/24         10.0.0.2       G0/1
192.168.3.0/24         10.0.0.3       G0/2

When a router receives a packet, it examines the destination IP address and looks for a matching route in its routing table.

The router then determines the appropriate next hop and/or outgoing interface and forwards the packet.

# Types of Routing

There are two main ways routes can be configured or learned:

# 1. Static Routing

In static routing, the network administrator manually configures the route on the router.

The administrator tells the router which destination network can be reached through a particular next hop or interface.

# 2. Dynamic Routing

In dynamic routing, routers use routing protocols to exchange information about networks and automatically learn routes.

Examples of dynamic routing protocols include:

OSPF
EIGRP
BGP
RIP

After configuring ip address to the interface of the router like this.
![alt text](configuration.png)
# image:
  ![alt text](RoutingTable.png)

Routers exchange routing information, calculate/select appropriate routes, and update their routing tables when the network changes.

The routing table can be viewed using:show ip route

For example:R1# show ip route
Routing Table Codes

The output of show ip route uses different codes to identify how each route was learned.

Some important codes are:

L — Local: A route to the router's own IP address configured on an interface. It uses a /32 prefix because it represents one specific IP address.
C — Connected: A route to the network directly connected to one of the router's interfaces.
S — Static: A route manually configured by the administrator.
O — OSPF: A route learned through OSPF.
D — EIGRP: A route learned through EIGRP.
R — RIP: A route learned through RIP.
B — BGP: A route learned through BGP.
Example from R1
C    192.168.1.0/24 is directly connected, GigabitEthernet0/2
L    192.168.1.1/32 is directly connected, GigabitEthernet0/2

Here:

C 192.168.1.0/24 means the 192.168.1.0/24 network is directly connected to R1 through GigabitEthernet0/2.
L 192.168.1.1/32 means 192.168.1.1 is R1's own IP address configured on GigabitEthernet0/2.

The same pattern appears for the other interfaces:

C    192.168.12.0/24 → directly connected through GigabitEthernet0/1
L    192.168.12.1/32 → R1's own interface IP

C    192.168.13.0/24 → directly connected through GigabitEthernet0/0
L    192.168.13.1/32 → R1's own interface IP

Therefore, when an IP address is configured on an interface and the interface is operational, the router automatically adds:

Connected route (C) → the directly connected network
Local route (L)     → the router's own interface IP

These routes help the router determine whether a destination is directly connected, and which interface should be used to forward the packet.

Note: C and L are automatically created routes. Dynamic routing protocols such as OSPF, EIGRP, and RIP are used to learn routes to remote networks that are not directly connected to the router.

# Route Selection

When a packet arrives at a router, the router checks the destination IP address and compares it with the routes in its routing table.

If multiple routes match the destination, the router chooses the most specific route, using the Longest Prefix Match rule.

Example

Suppose R1 has these routes:

C    192.168.1.0/24
L    192.168.1.1/32

If a packet arrives with:Destination IP: 192.168.1.1

Both routes can match:

192.168.1.0/24 → includes 192.168.1.1
192.168.1.1/32 → matches exactly 192.168.1.1

The router chooses:L    192.168.1.1/32

because /32 is more specific than /24.

The L route tells the router that 192.168.1.1 is its own IP address, so the packet is processed by the router itself rather than being forwarded to another device.

Longest Prefix Match

The router prefers the route with the longest matching prefix.

For example:

192.168.0.0/16
192.168.1.0/24
192.168.1.1/32

For destination:192.168.1.1

the /32 route is selected because it is the most specific match.

# Longest Prefix Match:
 When multiple routes match a destination IP, the router selects the route with the longest (most specific) prefix.

# What Happens If the Router Does Not Know the Destination?

If the router receives a packet and does not have a matching route in its routing table, it normally drops the packet.

However, if a default route exists, the router can use that route when no more specific route matches.

This is different from a switch.

A switch that does not know the destination MAC address can perform unknown-unicast flooding, sending the frame out the relevant ports except the port on which it arrived.

# image
  ![alt text](RoutingSelection.png)

** in ciscos lab we configured the ip address to interface of the routers lik ip address A like that..when configured the c and l routes are assigned in that route table **